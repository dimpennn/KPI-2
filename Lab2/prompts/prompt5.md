# Ітерація 5:

## Промпт
> Read following files:
> `Lab1/ERD.mmd`, `Lab2/gherkin.md`, `Lab2/user-stories.md`, `Lab2/tracing-matrix.md`.
> Align `UC-03` (`US-03` and `US-03-S1`…`US-03-S4`) with `Lab1/ERD.mmd` without adding any status attribute to `Receipt`.

> Follow next requirements:
> 1. In `Lab2/gherkin.md`:
>    - In `US-03-S1`, replace «статус оплати квитанції стає ПІДТВЕРДЖЕНО» with payment and reservation state changes: `Payment` becomes `AUTHORIZED` (ПІДТВЕРДЖЕНО), `Reservation` becomes `PAID` (ОПЛАЧЕНО), and `Receipt` is created with `borrowed_at` and `due_date` in UTC.
>    - In `US-03-S3`, replace «підтвердженою квитанцією» and «статус оплати квитанції змінюється на ПОВЕРНЕНО» so refund state belongs to `Payment` `REFUNDED` (ПОВЕРНЕНО), while `Receipt` records issuance only; state explicitly what happens to `Reservation` and `BookCopy` (`ДОСТУПНИЙ` / `AVAILABLE`) on cancellation before pickup.

> 2. In `Lab2/user-stories.md`:
>    - Align `US-03` acceptance criteria with `Reservation` (`PAID` vs `EXPIRED`), `Payment` (`AUTHORIZED`, `FAILED`, `REFUNDED`), and statusless `Receipt`.
> 3. In `Lab2/tracing-matrix.md`:
>    - Verify `US-03-S1`…`US-03-S4` and `ExtPayRefund` descriptions match the updated wording in `Lab2/gherkin.md`.

> Generate all artifacts in Ukrainian, preserving original English entity and enum names (`Payment`, `Reservation`, `Receipt`, `BookCopy`, `AUTHORIZED`, `PAID`, `REFUNDED`, `AVAILABLE`, `IN_USE`).
> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab1/ERD.mmd` (commit: `563d5ee919d208ac8596f8873a0fcce13ccde830`)
- Файли: `Lab2/gherkin.md`, `Lab2/user-stories.md`, `Lab2/tracing-matrix.md` (commit: `6e7b2353fd2dbee6a7aeb37903d568eebff93626`)

## Очікуваний результат
- `Lab2/gherkin.md`
- `Lab2/user-stories.md`
- `Lab2/tracing-matrix.md`

## Аудит результатів

- **Статус**: Прийнято

- **Хеш коміту згенерованих артефактів**: `7541c38de1a8293b04ac8bbf6d14586b2577d34c`

- **Згенеровані файли**:
- `Lab2/gherkin.md` оновлено
- `Lab2/user-stories.md` оновлено
- `Lab2/tracing-matrix.md` оновлено

- **Огляд результатів**:
    - **`Lab2/gherkin.md`**: стани `Payment`, `Reservation` і `BookCopy` узгоджено з `Lab1/ERD.mmd`, у `Receipt` немає статусу і він коректно створюється з датами отримання і повернення.
    - **`Lab2/tracing-matrix.md`**: опис сценаріїв синхронізовано з `gherkin.md`.
    - **`Lab2/user-stories.md`**: критерії прийняття `US-03` оновлено коректно.

- **Висновок**: всі необхідні файли було оновлено правильно, Receipt лишився без статусу просто як підтвердження оплати.