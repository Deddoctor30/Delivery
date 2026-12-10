# Кошелёк: виртуальный баланс + outbox + RabbitMQ + mock-банковский провайдер

> **Статус:** план (черновик). Источник правды по формату — `auth.md`;
> стек слоя — `03-backend-nestjs/README.md`.
> **Цель фичи:** пользователь пополняет виртуальный баланс (деньги не реальные),
> под капотом — полноценный асинхронный цикл как у настоящего платёжного продукта:
> outbox-паттерн, RabbitMQ, моковый банковский провайдер, доменные логи.
> Баланс используется для оплаты заказов и возвращается при отмене.

Формулировки нормативные: MUST — обязательно, SHOULD — рекомендуется, MUST NOT — запрещено.

---

## 1. Суть схемы

Пользователь отправляет запрос на пополнение → API создаёт **заявку (TopupRequest)**
со статусом `PENDING` и **одной транзакцией** с записью в **outbox-таблицу**
(атомарно). Отдельный **publisher** вычитывает outbox и публикует сообщение в
RabbitMQ. **Mock-провайдер** (эмуляция внешнего банка) принимает заявку,
«думает» как настоящая касса, отвечает событием. **Consumer результата** применяет
результат к балансу: списывает/зачисляет, пишет **ledger** (аппенд-лог движений)
и **доменный лог** события.

Принципы, общие с реальным продакшн-платежом:

- **API никогда не «ждёт» банк** — синхронно создаётся только заявка (202 Accepted).
  Результат приходит асинхронно через очередь.
- **Транзакция «заявка + outbox» атомарна** — после коммита заявка не может
  «потеряться» без намерения её обработать.
- **At-least-once доставка** — publisher ретраит **с publisher confirms**
  (`PUBLISHED` только после подтверждения брокера); дедупликация на потребителе
  условным обновлением `where status = PENDING`; после исчерпания attempts —
  `OutboxMessage.status = FAILED`.
- **Баланс — всегда в копейках** (`Int`), float MUST NOT (соглашение проекта).
- **Любое движение баланса — запись в ledger** с `balanceAfter` (возможна
  реконсиляция: `sum(entries) == balance`).

## 2. Поток данных (mermaid)

```mermaid
flowchart LR
  U[Клиент] -->|POST /wallet/deposit| API[Wallet API]
  API -->|tx: Topup PENDING + Outbox PENDING| DB[(Postgres)]
  PUB[Outbox publisher cron] -->|wallet.topup.requested| MQ[(RabbitMQ)]
  MQ --> MOCK[Mock-банк consumer]
  MOCK -->|wallet.topup.succeeded / failed| MQ
  MQ --> RES[Topup result consumer]
  RES -->|tx: FOR UPDATE баланс + ledger + лог| DB
  RES -.->|доменный лог| L[(Логи)]
  U -->|GET /wallet, GET /wallet/topups| API
```

## 3. Модель данных (Prisma)

Добавить в `prisma/schema.prisma` (миграция `add_wallet`):

```prisma
model Wallet {
  id            String  @id @default(uuid())
  userId        String  @unique
  balanceCents  Int     @default(0)
  updatedAt     DateTime @updatedAt
  user          User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  ledgerEntries LedgerEntry[]
}

model TopupRequest {
  id             String   @id @default(uuid())
  userId         String
  walletId       String
  amountCents    Int      // > 0
  status         TopupStatus @default(PENDING)
  idempotencyKey String? // опционален; дедуп сабмита (см. ниже)
  cardLast4      String?  // только последние 4 цифры, PAN MUST NOT храним
  providerMessageId String? // коррелирует ответ mock-банка
  errorMessage   String?  // причина FAILED (для пользователя нейтральная)
  createdAt      DateTime @default(now())
  finishedAt     DateTime?
  wallet         Wallet   @relation(fields: [walletId], references: [id], onDelete: Cascade)
  @@index([userId, createdAt])
  @@unique([userId, idempotencyKey]) // дедуп сабмита scoped по пользователю
}

model OutboxMessage {
  id        String   @id @default(uuid())
  topic     String
  payload   Json
  messageId String   @unique // дедупликация на стороне потребителя
  status    OutboxStatus @default(PENDING)
  attempts  Int      @default(0)
  publishedAt DateTime?
  createdAt DateTime @default(now())
  @@index([status, createdAt])
}

model LedgerEntry {
  id           String   @id @default(uuid())
  walletId     String
  type         LedgerType
  amountCents  Int      // положительное = зачисление, отрицательное = списание
  balanceAfter Int      // баланс после операции — якорь для реконсиляции
  refType      String   // "topup" | "order" | "order_refund"
  refId        String?
  createdAt    DateTime @default(now())
  wallet       Wallet   @relation(fields: [walletId], references: [id], onDelete: Cascade)
  @@index([walletId, createdAt])
}

enum TopupStatus { PENDING PROCESSING SUCCEEDED FAILED }
enum OutboxStatus { PENDING PUBLISHED FAILED } // FAILED — после исчерпания attempts
enum LedgerType { TOPUP DEBIT REFUND ADJUSTMENT }
```

Соглашения проекта сохраняются: ID — `uuid()`, деньги — `Int` (копейки),
даты — `DateTime` UTC. Связи `onDelete: Cascade` от `User` — кошелёк и
заявки умирают вместе с юзером.

### Ledger vs доменный лог

- **LedgerEntry** — финансовый факт, хранится в БД, нужен для баланса/реконсиляции.
- **Доменный лог события** (`PaymentEventLog`, таблица в БД ИЛИ `Logger`-вызовы):
  фиксирует каждый хоп — `topup.requested`, `provider.accepted`, `provider.succeeded`,
  `provider.declined`, `balance.applied`, `order.charged`, `order.refunded` —
  с `requestId`/`messageId` для трассировки (требование «в фоне запишет в логи»).
  Решение по хранению в БД — добавить `PaymentEventLog`; SHOULD начать с неё,
  потому что e2e-тест потом проверит «банк ответил и записал лог».

---

## 4. RabbitMQ: топология и контракты сообщений

### Топология

| Exchange          | Type   | Очередь                                                 | Bindings                                                |
| ----------------- | ------ | ------------------------------------------------------- | ------------------------------------------------------- |
| `wallet.topup`    | direct | `wallet.topup.requested`                                | routing key `topup.requested` (потребитель — mock-банк) |
| `wallet.provider` | direct | `wallet.topup.result`                                   | routing keys `topup.succeeded`, `topup.failed`          |
| `wallet.dlx`      | fanout | `wallet.topup.requested.dlq`, `wallet.topup.result.dlq` | dead-letter для рабочих очередей                        |

Итого два рабочих exchange: `wallet.topup` (заявки) и `wallet.provider`
(результаты банка). **Очередь на `topup.requested` одна** — две привязки к двум
очередям давали бы дубли сообщений. Рабочие очереди объявляются с аргументами
`x-dead-letter-exchange: wallet.dlx` и `x-message-ttl` (напр. 300000 мс) —
сообщение, не обработанное за время, уходит в DLQ, а не копится вечно.
DLQ-очереди без TTL/авто-удаления — для ручного разбора.

### Сообщения

`wallet.topup.requested`:

```json
{
  "messageId": "uuid",
  "topupId": "uuid",
  "userId": "uuid",
  "amountCents": 5000,
  "currency": "RUB",
  "cardLast4": "4242",
  "occurredAt": "ISO8601"
}
```

`wallet.topup.succeeded` / `wallet.topup.failed`:

```json
{
  "messageId": "uuid",
  "topupId": "uuid",
  "status": "SUCCEEDED",
  "providerCode": "MOCK_BANK_APPROVED",
  "providerMessage": "approved by mock bank",
  "processedAt": "ISO8601"
}
```

Правила:

- **Outbox → RabbitMQ** публикуется воркером **с publisher confirms**:
  статус `OutboxMessage` → `PUBLISHED` ставится только после подтверждения
  брокера (`confirm.select`). Без подтверждений теряются сообщения при
  рестарте.
- **Исчерпание попыток** (`attempts` > `MAX_ATTEMPTS`) → `OutboxMessage.status =
FAILED` (а не вечный PENDING) + запись в доменный лог; повтор — вручную.
- **Дедуп на стороне потребителя** — условным обновлением в той же транзакции,
  что и Side Effect: `updateMany({ where: { id: providerMessageId,
status: PENDING }, data: { status: PROCESSING } })`. Если `count === 0` —
  сообщение уже обрабатывалось/обрабатывается, пропускаем. Отдельная таблица
  дедупликации не нужна — состояние живёт в `TopupRequest.providerMessageId`/
  `status`.
- `messageId` — уникальный id сообщения; корреляция ответа банка с заявкой
  обязательна (`topupId`).
- Payload — plain JSON; версионирование сообщений отложено (см. §12).

## 5. Mock-банковский провайдер (эмуляция кассы)

Модуль `src/modules/wallet/mock-provider/` — отдельный consumer, который ведёт себя
как **внешний** платёжный шлюз:

- принимает `wallet.topup.requested`;
- **задержка ответа** — случайная 1–5 секунд (`sleep`), чтобы поведение было
  «как у банка» и e2e успевал проверить асинхронность; в тестах таймаут подменяется;
- **детерминированные сценарии** (управляемый рандом, не плагиат реального банка):
  - по умолчанию — `SUCCEEDED`;
  - **decline** с вероятностью `MOCK_PROVIDER_FAILURE_RATE` (env, по умолчанию 0.1);
  - **force-success / force-fail** по `cardLast4` из сообщения: `0000` → всегда
    FAILED; `1111` → всегда SUCCEEDED — удобно для e2e и демо. (PAN в сообщении
    нет — только `cardLast4`, см. §4.)
- валидирует заявку: `amountCents` > 0, корректный `messageId`, `topupId`;
- публикует результат в `wallet.provider` → очередь `wallet.topup.result`.

Важно: mock-банк **не хранит** баланс юзера — он только «проводит операцию» и
возвращает решение. Балансом владеет бэкенд (модуль `wallet`).

## 6. Изменения в контрактах API

Префикс `/api/v1`, ошибки — единый формат `AllExceptionsFilter`.

| Метод  | Путь                 | Описание                                                                                      |
| ------ | -------------------- | --------------------------------------------------------------------------------------------- |
| `POST` | `/wallet/deposit`    | Создать заявку на пополнение. Возвращает **202 Accepted** + `{ topupId, status: "PENDING" }`. |
| `GET`  | `/wallet`            | Текущий баланс `{ balanceCents }`.                                                            |
| `GET`  | `/wallet/topups`     | История пополнений (page/limit), включая `PENDING/FAILED`.                                    |
| `GET`  | `/wallet/topups/:id` | Статус конкретной заявки (для polling клиентом).                                              |

### DTO `DepositDto` (class-validator)

- `amountCents`: `@IsInt() @IsPositive() @Max(WALLET_DEPOSIT_LIMIT_CENTS)` (лимит
  одной заявки — см. env), `@ApiProperty()`.
- `cardNumber`: `@IsString() @Matches(/^\d{16}$/)` — ровно 16 цифр, **проверка
  Луна** (удваиваем каждую вторую цифру, считая **справа**; если результат > 9 —
  вычитаем 9; суммируем все цифры; валидно при `sum % 10 === 0`); в БД сохраняем
  только `last4`.
- `expiryMonth`: `@IsInt() @Min(1) @Max(12)`.
- `expiryYear`: `@IsInt()`; «год не в прошлом» — проверка **в сервисе**
  (сравнение с текущим годом/месяцем), т.к. статичный `@Max` на год не годится.
- `cvc`: `@IsString() @Matches(/^\d{3}$/)`.
- `Idempotency-Key` (заголовок, опционально): при повторе с тем же ключом **того
  же пользователя** — возвращаем **существующую** заявку, а не создаём дубль
  (MUST). Дедуп через `@@unique([userId, idempotencyKey])` — scoped по
  пользователю, чужой ключ не вернёт чужую заявку.

### Защита от брутфорса / абуза

- **Throttling** — `@nestjs/throttler`: на `/wallet/*` жёсткий лимит
  (SHOULD 10 req/min на IP). Тесты отключают throttler через `overrideGuard`
  (как уже сделано в `test/utils.ts`).
- **Идемпотентность** — `Idempotency-Key` + `@@unique([userId, idempotencyKey])`;
  повторный запрос не создаёт вторую заявку.
- **Баланс под блокировкой** — все изменения баланса в `prisma.$transaction`
  с `SELECT ... FOR UPDATE` (или условный `updateMany { balanceCents: { gte: amount } }`)
  — защита от race condition при параллельных депозитах/списаниях.
- **Валидация на границе** — глобальный `ValidationPipe` уже включён
  (`whitelist`, `forbidNonWhitelisted`, `transform`).
- `userId` берём только из токена (`@CurrentUser()`) — чужой баланс пополнить нельзя.

## 7. Изменения в заказах (charge / refund)

Полный цикл: баланс реально участвует в оплате.

- `POST /orders` — **до** создания заказа проверяем `Wallet.balanceCents >= totalAmount`.
  - Не хватает → `402 Payment Required` + код `INSUFFICIENT_FUNDS` (или `409`,
    решаем на этапе; SHOULD `402` — семантически точнее).
  - Хватает → в той же `$transaction`: `Wallet.balanceCents -= total` (FOR UPDATE),
    `LedgerEntry { type: DEBIT, refType: "order" }`, создание `Order`.
- `POST /orders/:id/cancel` — при отмене **возвращаем** сумму на баланс:
  `balanceCents += order.totalAmount`, `LedgerEntry { type: REFUND, refType: "order_refund" }`.
  Флаг `refunded: true` оставляем как есть (он уже стоит).
- Идемпотентность: повторная отмена уже отменённого заказа → `409 ORDER_NOT_CANCELLABLE`
  (уже есть в state-machine); повторный refund не создаём (проверка по ledger).

> ВНИМАНИЕ: это меняет существующее поведение `orders` (сейчас `refunded: true`
> ставится, но деньги нигде не двигались). Правки в `orders.service.ts` и
> e2e `order.e2e-spec.ts` — часть этапа W7.

## 8. Конфигурация

Добавить в `env.validation.ts` (fail fast как остальные):

| Переменная                   | Назначение              | Пример                              |
| ---------------------------- | ----------------------- | ----------------------------------- |
| `RABBITMQ_URL`               | подключение к Rabbit    | `amqp://guest:guest@localhost:5672` |
| `MOCK_PROVIDER_FAILURE_RATE` | доля отказов mock-банка | `0.1`                               |
| `WALLET_DEPOSIT_LIMIT_CENTS` | лимит одной заявки      | `100000000`                         |

В `package.json`: **`@golevelup/nestjs-rabbitmq`** (топология exchanges/queues/
binding декларативно, `@EventPattern`/`@RabbitSubscribe` для потребителей),
`amqplib` (низкоуровневый драйвер). Голый `@nestjs/microservices` **не берём** —
его `ClientProxy`/`Server` привязаны к AMQP-клиентам без удобной топологии.
В `docker-compose.yml`: сервис `rabbitmq` + healthcheck; `backend` получает
`RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672` и `depends_on: rabbitmq`.

## 9. Тестирование и покрытие (nyc/jest)

- **Unit** (`*.spec.ts`): логика сервиса кошелька, валидация DTO (Luhn, лимиты),
  publisher (выборка PENDING → publish → PUBLISHED), mock-provider (сценарии success/fail),
  result-consumer (дедупликация, FOR UPDATE, ledger).
- **E2E** (`test/wallet.e2e-spec.ts`): реальный Rabbit через docker-compose override +
  тестовая БД. Сценарии:
  - депозит → polling `GET /wallet/topups/:id` → `SUCCEEDED`, баланс увеличился, ledger есть;
  - force-fail карта → `FAILED`, баланс не изменился;
  - повторный депозит с тем же `Idempotency-Key` → одна заявка;
  - заказ с баланса → списание + ledger DEBIT;
  - отмена → возврат + ledger REFUND;
  - нехватка средств → 402.
- **Покрытие (nyc/istanbul):** в `package.json` добавить `coverageThreshold`
  для `src/modules/wallet/**` — SHOULD ≥ 80% (бизнес-логика кошелька критична).
  Текущий `test:cov` уже использует jest-coverage; добавляем порог.

## 10. Этапы реализации

Формат как в `PLAN.md`: цель / что делаешь / как проверить / коммит.

### Этап W1 — RabbitMQ в инфраструктуре ⏱️ 1ч

- Добавить `rabbitmq` в `docker-compose.yml` (+healthcheck, `depends_on` у backend).
- `.env.example` + `env.validation.ts`: `RABBITMQ_URL`.
- `npm i @golevelup/nestjs-rabbitmq amqplib`.
- **Проверить:** `docker compose up -d rabbitmq` → контейнер `healthy`,
  UI `http://localhost:15672` (guest/guest) открывается.
- **Коммит:** `feat(backend): rabbitmq in docker-compose + config`

### Этап W2 — Prisma-схема кошелька ⏱️ 1ч

- Модели `Wallet`, `TopupRequest`, `OutboxMessage`, `LedgerEntry`, `PaymentEventLog` + enums.
- `npx prisma migrate dev --name add_wallet`.
- **Проверить:** `npx prisma studio` — таблицы на месте.
- **Коммит:** `feat(backend): wallet schema (wallet, topup, outbox, ledger)`

### Этап W3 — Wallet-модуль: ручка пополнения ⏱️ 2ч

- `src/modules/wallet/` — controller/service/dto.
- `POST /wallet/deposit`: Luhn + лимиты + идемпотентность; транзакция
  `TopupRequest(PENDING)` + `OutboxMessage(PENDING)`; ответ 202.
- `GET /wallet`, `GET /wallet/topups`, `GET /wallet/topups/:id`.
- **Проверить:** депозит → `202` + PENDING; повтор с тем же ключом → та же заявка.
- **Коммит:** `feat(backend): wallet deposit endpoint with idempotency`

### Этап W4 — Outbox publisher ⏱️ 1.5ч

- `src/core/outbox/` — сервис-поллер (`@Cron`/`@Interval`): выбирает
  `OutboxMessage(PENDING)`, публикует в Rabbit **с publisher confirms**,
  ставит `PUBLISHED` только после подтверждения; ретраит с ограничением
  `attempts`, после исчерпания → `FAILED`.
- Топология (exchanges/queues/binding + DLQ) — через `RabbitMQModule.forRoot`
  (`@golevelup/nestjs-rabbitmq`).
- **Проверить:** после депозита в очереди `wallet.topup.requested` появляется
  сообщение; в БД `OutboxMessage.status = PUBLISHED`.
- **Коммит:** `feat(backend): outbox publisher with confirms and retries`

### Этап W5 — Mock-банк consumer ⏱️ 1.5ч

- `src/modules/wallet/mock-provider/` — `@EventPattern`/`@RabbitSubscribe`
  (`@golevelup/nestjs-rabbitmq`) на `topup.requested`: задержка 1–5с, сценарии
  (success/fail/force-карты по `cardLast4`), публикация результата.
  (`@SubscribeMessage` — WebSocket-декоратор, здесь НЕ используется.)
- **Проверить:** заявка получает ответ (SUCCEEDED или FAILED) в очереди result.
- **Коммит:** `feat(backend): mock payment provider consumer`

### Этап W6 — Результат-consumer + ledger + доменный лог ⏱️ 2ч

- `@EventPattern`/`@RabbitSubscribe` на `topup.succeeded|failed`: дедупликация
  условным обновлением (`where status = PENDING`), `SELECT ... FOR UPDATE`,
  обновление баланса, `LedgerEntry`, `PaymentEventLog`.
- Перевод `TopupRequest` в `SUCCEEDED`/`FAILED`.
- **Проверить:** баланс увеличился/не увеличился, ledger заполнен, лог записан.
- **Коммит:** `feat(backend): topup result consumer with ledger and event log`

### Этап W7 — Интеграция с заказами (charge/refund) ⏱️ 2ч

- `orders.service.ts`: списание баланса при создании (FOR UPDATE, проверка),
  возврат при отмене (ledger REFUND), идемпотентность.
- Правки `order.e2e-spec.ts`.
- **Проверить:** заказ с баланса списывает; отмена возвращает; нехватка → 402.
- **Коммит:** `feat(backend): order charge and refund via wallet balance`

### Этап W8 — Троттлинг + покрытие + e2e ⏱️ 2ч

- Унификация `ThrottlerModule` в глобальный (сейчас `forRoot` в auth/products
  модулях — технический долг; выводим в `app.module.ts`).
- Жёсткий лимит на `/wallet/*`.
- `coverageThreshold` для wallet ≥ 80%.
- `test/wallet.e2e-spec.ts` (все сценарии из §9).
- **Проверить:** `npm run test:e2e` зелёный; `npm run test:cov` pass-порог.
- **Коммит:** `test(backend): wallet e2e + coverage threshold`

### Этап W9 — Документация + правка спецификации ⏱️ 0.5ч

- `03-backend-nestjs/README.md`: RabbitMQ, топология, переменные, команды.
- **Правка `01-requirements/backend/README.md` §10** (см. §11).
- Обновить `agents/plans.md` (строка wallet.md).
- **Коммит:** `docs(backend): wallet docs and spec update`

## 11. Правка `01-requirements/backend/README.md` §10

Сейчас в §10 («Что НЕ делаем в MVP») записано:

> - Очереди (Bull/BullMQ) — cron достаточно. Redis в проекте есть, но только под auth-сессии.

Это конфликтует с вводимой фичей. Предлагается заменить на:

> - ~~Очереди (Bull/BullMQ)~~ — **заменено**: для асинхронного платёжного цикла
>   (outbox → RabbitMQ → mock-провайдер) используем **RabbitMQ**
>   (`@golevelup/nestjs-rabbitmq`).
>   Bull/BullMQ по-прежнему не в MVP. Redis остаётся только под auth-сессии.

Также добавить в §1 (таблица стек) строку: **Message broker — RabbitMQ
(AMQP, `@golevelup/nestjs-rabbitmq`)**.

## 12. Что НЕ делаем в этой фиче (осознанно)

- Реальные эквайринг-интеграции, 3-D Secure, токенизация карт, PSD2.
- Хранение PAN/CVC в БД (только `last4`; карта — моковая).
- Отдельный микросервис банка (мокается consumer'ом в том же приложении).
- Версионирование сообщений (payload plain JSON; введём при первом breaking change).
- WebSocket/SSE для статуса пополнения (клиент поллит `GET /wallet/topups/:id`).

## 13. Открытые вопросы (на утверждение перед W1)

- [ ] Код нехватки средств: `402` или `409`? (SHOULD `402`.)
- [ ] Лимит одной заявки: `WALLET_DEPOSIT_LIMIT_CENTS = 100000000` копеек
      = **1 000 000 ₽** — ок? (значение env не меняем; если нужен лимит 10 000 ₽ —
      поправить и здесь, и в `.env.example`.)
- [ ] Порог троттлинга `/wallet/*`: 10 req/min на IP — ок?
- [ ] `PaymentEventLog` в БД или только `Logger`? (SHOULD в БД — проще тестировать.)
- [ ] Mock-банк: отдельный контейнер или consumer в том же приложении? (План — в том же.)
- [ ] Покрытие wallet: ≥ 80% — согласно?
