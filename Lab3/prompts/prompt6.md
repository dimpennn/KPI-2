# Ітерація 6:

## Промпт
> Read following files:
> `Lab1/ERD.mmd`, `Lab2/gherkin.md`, `Lab2/tracing-matrix.md`, `Lab2/use-case-diagram.puml`, `Lab3/spec.md`, `Lab3/adr/0006-payment-grace-period.md`, and the Iteration 5 diagrams (`Lab3/scenario-1.puml` to `Lab3/scenario-4.puml`).
> Fix all syntax, control-flow, and UML notation issues from Iteration 5 across `Lab3/scenario-1.puml` to `Lab3/scenario-4.puml`, and render all `.puml` files to `.png`.

> Follow next requirements:
> scenario-1.puml (US-03-S1):
> - Split Backend activation across POST .../payment and webhook.
> - Move GET .../reservations/{id} to Frontend -> Backend -> Database (fetchReservation), drop nested activate Frontend; show "Payment successful..." only on PAID.

> scenario-2.puml (US-03-S2):
> - Deactivate Gateway once after redirect; remove AUTHORIZED branch, webhook carries DECLINED.
> - After redirect, Frontend queries Backend before showing declined message.
> - No Receipt, BookCopy not IN_USE.

> scenario-3.puml (US-03-S3):
> - Guard: BookCopy.status != IN_USE (pre-pickup), Reservation == PAID, Payment == AUTHORIZED.
> - Set: Payment -> REFUNDED, Reservation -> CANCELLED (with version), BookCopy -> AVAILABLE.
> - Keep separate from late-webhook auto-refund (ADR 0006).

> scenario-4.puml (US-03-S4):
> - break nowUTC >= expires_at: expireReservation (version, EXPIRED, AVAILABLE), logPaymentAttemptSkipped, 410 Gone.
> - After end: show continuation, then deactivate Backend.

> - Enforce UML notation across all four diagrams:
>    - Never place `activate` or `deactivate` on actors (`User`).
>    - Never terminate a participant's activation bar inside one branch of a fragment when that execution spans the fragment; deactivate after `end`.
>    - Include at least one combined fragment (`alt`, `opt`, `break`, or `loop`) per diagram.

> Generate all artifacts in English.
> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab1/ERD.mmd` (commit: `563d5ee919d208ac8596f8873a0fcce13ccde830`)
- Файли: `Lab2/gherkin.md`, `Lab2/tracing-matrix.md`, `Lab2/use-case-diagram.puml` (commit: `7541c38de1a8293b04ac8bbf6d14586b2577d34c`)
- Файл: `Lab3/adr/0006-payment-grace-period.md` (commit: `a1884d808123f24514c75734fc472550b60a3fc7`)
- Файл: `Lab3/spec.md` (commit: `b8f4703affef045efaf44467ae84509dd6d5dad8`)
- Файли: `Lab3/scenario-1.puml`…`Lab3/scenario-4.puml` (ітерація 5, commit: `ac52a2f7fd2163e01360104349661e90cbb82a19`)

## Очікуваний результат

- `Lab3/scenario-1.puml` + `Lab3/scenario-1.png`
- `Lab3/scenario-2.puml` + `Lab3/scenario-2.png`
- `Lab3/scenario-3.puml` + `Lab3/scenario-3.png`
- `Lab3/scenario-4.puml` + `Lab3/scenario-4.png`

## Аудит результатів

- **Статус**: Прийнято

- **Хеш коміту згенерованих артефактів**: `bf7279bcbc1059874b7553ec4dc01d553536eb5e`

- **Згенеровані файли**:
- `Lab3/scenario-1.puml` оновлено
- `Lab3/scenario-2.puml` оновлено
- `Lab3/scenario-3.puml` оновлено
- `Lab3/scenario-4.puml` оновлено
- `Lab3/scenario-1.png` оновлено
- `Lab3/scenario-2.png` оновлено
- `Lab3/scenario-3.png` оновлено
- `Lab3/scenario-4.png` оновлено

- **Огляд результатів**:
    - У всіх чотирьох файлах прибрано `hide footbox` і неіснуючу команду `duplicate participants`, знято `activation bars` з `User`, видалено `UC-05` та касира
    - Усі редіректи оформлено пунктирною стрілкою `-->`, а в кожній діаграмі є щонайменше один комбінований фрагмент (`alt`, `opt`, `break`).
    - **`scenario-1.puml` (`US-03-S1`)**: `Payment` створюється зі статусом `PENDING` і `graceExpiresAt = expires_at + 5m UTC`, `Receipt` лишається без статусу (а лише з `borrowed_at` та `due_date UTC`), а повідомлення про успіх іде лише в гілці `Reservation.status == PAID`.
    - **`scenario-2.puml` (`US-03-S2`)**: `Receipt` не створюється, `BookCopy` не переходить у `IN_USE`. Перевірка `nowUTC < expires_at`.
    - **`scenario-3.puml` (`US-03-S3`)**: `Payment` переходить у `REFUNDED`, `Reservation` - у `CANCELLED`, `BookCopy` - у `AVAILABLE`.
    - **`scenario-4.puml` (`US-03-S4`)**: смуга активації `Backend` охоплює `break` і закривається після `end`; `expireReservation` і `logPaymentAttemptSkipped` стоять усередині `break` до `410 Gone`, а після `end` показано продовження для валідного TTL.

- **Необхідні зміни**: Відсутні

- **Висновок**: Синтаксичні, нотаційні й логічні зауваження ітерації 5 у `.puml` усунуто. Всі рендери правильні, читабельні, розгорнуті