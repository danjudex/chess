# Chess Realtime Server Architecture

Elysia (Bun), WebSockets, NATS, Stockfish, PostgreSQL

---

## 1. Цель

Утверждение технологического стека и архитектуры.

Проект: Real-time Web Chess Server

Основные цели:

- низкая latency
- масштабируемость
- отсутствие блокирующих операций
- контроль CPU-bound задач

---

## 2. Нефункциональные требования

- WebSocket latency < 10 ms
- тысячи одновременных соединений
- асинхронная обработка
- CPU-bound расчёты (Stockfish)
- горизонтальное масштабирование

---

## 3. Общая архитектура

```mermaid
flowchart LR
    Client["Client<br/>(Browser / App)"]
    WS["Elysia Web Server<br/>(WebSocket + HTTP)"]
    NATS["NATS<br/>(Message Bus)"]
    SF["Stockfish Worker Pool"]
    DB["PostgreSQL"]

    Client -- WebSocket --> WS
    WS -- Publish / Subscribe --> NATS
    NATS -- Queue Group --> SF
    WS -- Read / Write --> DB
    SF -- Engine Result --> NATS
```

---

## 4. Web-сервер: Elysia + Bun

Причины выбора:

- нативные WebSockets Bun
- минимальный runtime overhead
- высокая пропускная способность
- типизация без лишней runtime-валидации

Преимущества для фронтенда (Next.js, SPA + SSR):

- единые TypeScript-контракты между backend и frontend (DTO/events)
- меньше рассинхронизации типов при развитии API и WS-сообщений
- удобная интеграция с Next.js: SSR для SEO-страниц и SPA-режим для игрового realtime UI
- предсказуемая модель сообщений для WS-каналов (`move_applied`, `engine_analysis`)
- упрощение onboarding: frontend и backend работают с одинаковой доменной моделью

Риски:

- молодая экосистема

Митигация:

- минимум зависимостей
- изоляция логики через message bus

---

## 5. Архитектурный стиль

Event-driven архитектура.

Роли:

- Web-сервер — оркестратор
- воркеры — вычисления
- message bus — транспорт

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Elysia
    participant N as NATS
    participant S as Stockfish

    C->>W: WS move
    W->>W: validate
    W->>N: chess.engine.request
    N->>S: dispatch (queue group)
    S->>N: chess.engine.response
    N->>W: engine result
    W->>C: WS broadcast
```

---

## 6. Message Bus: NATS

Причины выбора:

- sub-millisecond latency
- простая эксплуатация
- queue groups
- подходит для RPC-like сценариев

Почему не Kafka:

- избыточная сложность
- высокий operational cost

Почему не Redis Pub/Sub:

- отсутствие durability
- отсутствие backpressure
- отсутствие consumer groups

---

## 7. Stockfish Worker Pool

Проблема:

- CPU-bound вычисления
- невозможность выполнения в Web-сервере

Решение:

- отдельные воркеры
- один Stockfish на процесс
- балансировка через NATS queue group

```mermaid
flowchart TB
    NATSQ["NATS Subject<br/>chess.engine.request"]
    W1["Worker 1<br/>Stockfish"]
    W2["Worker 2<br/>Stockfish"]
    W3["Worker N<br/>Stockfish"]

    NATSQ --> W1
    NATSQ --> W2
    NATSQ --> W3
```

---

## 8. Управление состоянием

Источник истины:

- PostgreSQL

Хранится:

- игры
- ходы
- FEN позиции
- статус партии

```mermaid
erDiagram
    GAME ||--o{ MOVE : has
    GAME {
        uuid id
        string status
        string fen
        timestamp created_at
    }
    MOVE {
        uuid id
        uuid game_id
        string move
        string fen_after
        timestamp created_at
    }
```

---

## 9. Поток обработки хода

### 9.1 Контракт событий

Request (`chess.engine.request`):

```json
{
  "event_id": "uuid",
  "correlation_id": "uuid",
  "game_id": "uuid",
  "move_uci": "e2e4",
  "fen_before": "string",
  "created_at": "timestamp"
}
```

Response (`chess.engine.response`):

```json
{
  "event_id": "uuid",
  "correlation_id": "uuid",
  "game_id": "uuid",
  "best_move_uci": "e7e5",
  "evaluation_cp": 24,
  "depth": 16,
  "status": "ok | timeout | error",
  "created_at": "timestamp"
}
```

### 9.2 Happy path

```mermaid
sequenceDiagram
    participant Client
    participant WS as Elysia
    participant DB as PostgreSQL
    participant NATS
    participant Engine as Stockfish

    Client->>WS: WS move
    WS->>NATS: subscribe chess.engine.response (startup)
    WS->>WS: validate move + idempotency key
    WS->>DB: save move + update FEN (tx)
    WS->>NATS: publish chess.engine.request (with correlation_id)
    WS->>Client: broadcast move_applied
    NATS->>Engine: request
    Engine->>NATS: publish chess.engine.response (same correlation_id)
    NATS->>WS: deliver by subscription
    WS->>DB: save engine analysis (optional)
    WS->>Client: broadcast engine_analysis
```

### 9.3 Failure path (timeout / retry)

```mermaid
sequenceDiagram
    participant WS as Elysia
    participant NATS
    participant Engine as Stockfish
    participant DB as PostgreSQL

    WS->>NATS: publish chess.engine.request
    NATS->>Engine: request
    Engine--xNATS: no response in timeout
    WS->>WS: timeout reached
    WS->>DB: mark analysis_pending
    WS->>Client: move accepted, analysis pending
    WS->>NATS: retry with same correlation_id
```

### 9.4 Гарантии и инварианты

- `correlation_id` связывает request/response и защищает от дубликатов.
- Elysia получает ответ не "напрямую", а через подписку на `chess.engine.response`.
- Запись хода и обновление FEN выполняются транзакционно в PostgreSQL.
- Повторная доставка событий обрабатывается идемпотентно по `event_id`.
- На время расчёта движка event loop WebSocket-сервера не блокируется.
- При недоступности движка партия продолжается, анализ может быть отложен.

---

## 10. Масштабирование

- Web-серверы stateless
- Stockfish масштабируется добавлением воркеров
- NATS — центральная шина событий
- Рекомендуемый load balancer: HAProxy (без vendor lock-in)
- Nginx допустим, но для high-concurrency WebSocket обычно выбирается HAProxy
- WebSocket routing: sticky sessions только при наличии локального session state

```mermaid
flowchart LR
    LB["HAProxy"]
    WS1["Elysia #1"]
    WS2["Elysia #2"]
    NATS["NATS"]
    SF["Stockfish Pool"]

    LB --> WS1
    LB --> WS2
    WS1 --> NATS
    WS2 --> NATS
    NATS --> SF
```

---

## 11. Отказоустойчивость

- падение воркера не влияет на WS
- повторные попытки через NATS
- таймауты расчётов
- идемпотентные события

---

## 12. Итог

Выбранный стек:

- подходит для real-time нагрузки
- минимизирует latency
- масштабируется горизонтально
- не создаёт технический долг

---

## 13. Предлагаемое решение

Утвердить стек:

- Elysia + Bun (WebSocket gateway)
- Next.js frontend (гибрид SPA + SSR для SEO)
- NATS (message bus)
- Stockfish worker pool
- PostgreSQL (state и history)

---

## 14. Q&A
