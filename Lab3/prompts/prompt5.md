# Ітерація 5:

## Промпт
> Read following files:
> `Lab1/ERD.mmd`, `Lab2/gherkin.md`, `Lab2/tracing-matrix.md`, `Lab2/use-case-diagram.puml`, `Lab3/spec.md`, `Lab3/adr/0006-payment-grace-period.md`.
> Redo Lab 3 so it covers `UC-03` with one sequence diagram per Gherkin scenario (`US-03-S1` to `US-03-S4`) and render all `.puml` files to `.png`.

> Follow next requirements:
> 1. Remove `UC-05` and the out-of-scope cashier/POS diagram.
> 2. Update references for adr-0005 to ard-0006.
> 3. Create four separate PlantUML sequence diagrams and PNG renders:
>    - `Lab3/scenario-1.puml` + `Lab3/scenario-1.png` -> `US-03-S1` (successful online payment). Keep `Payment` creation with `PENDING` and `graceExpiresAt = expires_at + 5m UTC`, `Reservation.version`, and `ReservationStatus = PAID`. If the late-webhook grace-period / version-conflict guard from ADR `0006` stays in `scenario-1.puml`, place `GET /api/v1/reservations/{reservation_id}` and `"Payment successful..."` strictly inside the confirmed `PAID` branch.
>    - `Lab3/scenario-2.puml` + `Lab3/scenario-2.png` -> `US-03-S2` (payment authorization declined). Webhook returns non-authorized status, `Backend` calls `markPaymentFailed`, creates no `Receipt`, keeps `BookCopy` out of `IN_USE`, and `Frontend` displays a payment-declined message.
>    - `Lab3/scenario-3.puml` + `Lab3/scenario-3.png` -> `US-03-S3` (user-initiated refund when cancelling a paid order before pickup,). Verify paid `Reservation` + `Payment`, call `Gateway` refund, update `Payment` to `REFUNDED`, update `Reservation` and release `BookCopy` to `AVAILABLE` using `version`, and show cancellation/refund confirmation. Keep this distinct from ADR `0006`'s automatic late-webhook refund.
>    - `Lab3/scenario-4.puml` + `Lab3/scenario-4.png` -> `US-03-S4` (payment attempt after reservation TTL expires, `nowUTC >= expires_at`). Use a `break` combined fragment so `Backend`'s activation bar encloses the fragment and deactivates cleanly after `end`; expire `Reservation` with `version`, return `BookCopy` to `AVAILABLE`, and display the expired-reservation error.
> 4. Enforce UML notation across all four diagrams:
>    - Never place `activate` or `deactivate` on actors (`User`).
>    - Never terminate a participant's activation bar inside one branch of a fragment when that execution spans the fragment; deactivate after `end`.
>    - Include at least one combined fragment (`alt`, `opt`, `break`, or `loop`) per diagram and duplicate all participants/actors at the bottom.

> Generate all artifacts in English.
> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab1/ERD.mmd` (commit: `563d5ee919d208ac8596f8873a0fcce13ccde830`)
- Файли: `Lab2/gherkin.md`, `Lab2/tracing-matrix.md`, `Lab2/use-case-diagram.puml` (commit: `7541c38de1a8293b04ac8bbf6d14586b2577d34c`)
- Файл: `Lab3/adr/0006-payment-grace-period.md` (commit: `a1884d808123f24514c75734fc472550b60a3fc7`)
- Файл: `Lab3/spec.md` (commit: `b8f4703affef045efaf44467ae84509dd6d5dad8`)

## Очікуваний результат

- `Lab3/scenario-1.puml` + `Lab3/scenario-1.png` 
- `Lab3/scenario-2.puml` + `Lab3/scenario-2.png` 
- `Lab3/scenario-3.puml` + `Lab3/scenario-3.png` 
- `Lab3/scenario-4.puml` + `Lab3/scenario-4.png` 

## Аудит результатів

- **Статус**: Не прийнято

- **Хеш коміту згенерованих артефактів**: `ac52a2f7fd2163e01360104349661e90cbb82a19`

- **Згенеровані файли**:
- `Lab3/scenario-1.puml` оновлено
- `Lab3/scenario-2.puml` оновлено
- `Lab3/scenario-3.puml` створено
- `Lab3/scenario-4.puml` створено

- **Огляд результатів**:
    - Прибрано `UC-05` із касиром, створено окремі файли під `US-03-S1`…`US-03-S4`.
    - У всіх 4 файлах поєднано `hide footbox` і неіснуючий рядок `duplicate participants`.

- **Необхідні зміни**:
    - Видалити `hide footbox` і `duplicate participants` у всіх чотирьох `.puml`; поставити замінити `->` - `-->` для всіх редіректів.

- **Висновок**: всі рендери падають з помилкою, продивитись їх неможливо