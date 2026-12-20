# Ітерація 3:

## Промпт
> Read following files:
> `Lab3/spec.md`, `Lab2/use-case-diagram.md`, `Lab1/ERD.md`.
> Fix and update `Lab3/scenario-1.puml` and `Lab3/scenario-2.puml` based on the Iteration 2 audit feedback, and re-render them to `Lab3/scenario-1.png` and `Lab3/scenario-2.png`.

> Follow next requirements:
> 1. In both `scenario-1.puml` and `scenario-2.puml`: duplicate all participants/actors at the bottom of the lifelines.
> 2. In `scenario-1.puml`, fix `Backend` activation bars:
>    - Add the missing `activate Backend` right after the initial `Frontend -> Backend: POST ...` request.
>    - Move the second `activate Backend` to right after `Gateway -> Backend: webhook POST ...`.
>    - Remove `deactivate Backend` from inside the inner `alt`/`else` branches (`Payment.status == AUTHORIZED`) and place a single `deactivate Backend` after `end` (right after `Backend --> Gateway: 200 OK`).
> 3. In `scenario-1.puml`, persist a `Payment` record with status `PENDING` in the database right after creating the payment session, so `paymentId` exists before `finalizeReservation` or `markPaymentFailed` is called.
> 4. In `scenario-1.puml`, use `ReservationStatus` `PAID` instead of `FULFILLED` in `finalizeReservation` and in the final `GET /api/v1/reservations/{reservation_id}` response (step 23), as the book is awaiting delivery.
> 5. In `scenario-1.puml`, replace `now < expires_at` with `nowUTC < expires_at`.

> Generate all artifacts in English.
> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab1/ERD.mmd`(commit: `6d264af5e57db91bbdf4f144cf84f9784b86d2bd`)
- Файли: `Lab2` (commit: `6e7b2353fd2dbee6a7aeb37903d568eebff93626`)
- Файл: `Lab3/spec.md` (commit: `9098276f863c2bd664a4c2d122e1e7fa7c2c4c19`)

## Очікуваний результат
- `scenario-1.puml`
- `scenario-2.puml`
- `scenario-1.png`
- `scenario-2.png`

## Аудит результатів

- **Статус**: Прийнято

- **Хеш коміту згенерованих артефактів**: `dca9c4f26af0ae5dc6305c8e667147e2f54ea921`

- **Згенеровані файли**:
- `scenario-1.puml` оновлено
- `scenario-2.puml` оновлено
- `scenario-1.png` оновлено
- `scenario-2.png` оновлено

- **Огляд результатів**:
    - **`scenario-1.puml` та `scenario-1.png`**:
        - Виправлено життєвий цикл `activation bars` для `Backend`.
        - Додано збереження початкового запису `Payment` зі статусом `PENDING` одразу після створення платіжної сесії.
        - Узгоджено статуси та часові перевірки з ERD і вимогами виправлено `ReservationStatus` на `PAID` замість `FULFILLED` для оплаченого замовлення, що очікує доставки, та уточнено перевірку терміну дії броні у форматі UTC (nowUTC).
        - Продубльовано всіх учасників і акторів у кінці ліній життя.
    - **`scenario-2.puml` та `scenario-2.png`**:
        - Продубльовано всіх учасників і акторів у кінці ліній життя.
- **Необхідні зміни**: Відсутні

- **Висновок**: Усі проблеми усунуто. Sequence-діаграми та їхні графічні рендери повністю відповідають вимогам `spec.md`, моделі даних `ERD.mmd` і сценаріям попередніх робіт.