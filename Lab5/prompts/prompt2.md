# Ітерація 2:

## Промпт
> Read `Lab5/spec.md` and `Lab5/artifacts/component-diagram.puml`.
> Refactor `component-diagram.puml` to fix all Iteration 1 audit issues with valid UML 2 PlantUML syntax, and regenerate `Lab5/artifacts/component-diagram.png`.
>
> 1. Syntax & Layout:
> - `skinparam`: `componentStyle uml2`, `linetype ortho`, `monochrome true`, `shadowing false`; `top to bottom direction`.
> - Valid `component` syntax with unique `as` aliases, or duplicate names.
> - Align top-to-bottom (`Web UI` -> `REST API` -> `Services` -> `Data Access Layer` -> `DimPenShelf DB`) using hidden links if needed; minimal crossings.
>
> 2. Boundary, Actors & Scope:
> - `rectangle "DimPenShelf"` with `component "Web UI" as WebUI`, `component "DimPenShelf Backend" as Backend` (use `component`, not `rectangle`, for ports), and `database "DimPenShelf DB" as DB` (no wrapper rectangles).
> - Outside: `actor Reader`, `actor Author` (`Author -|> Reader`, no `<<Reader>>`), `component "Payment Gateway" as PG <<external>>`, `component "Delivery Service" as ExtDS <<external>>`.
> - Connect `Reader` to `WebUI` and `IPaymentPage` (`PG`, `HTTP 302` -> `3D Secure`).
> - Single `component "Data Access Layer" as DAL` (not 8 separate entity components); remove `<<internal>>` from `DeliveryService`.
> - Exclude: `EARS-11`, `OAuth`, `Email/SMS`, `Message Queue`, `CASHIER`, `CASH`, `POS_TERMINAL`.
>
> 3. Ports & Interfaces (`-()` / `--(`):
> - Remove external `REST API <<boundary>>` and `Services <<boundary>>` rectangles.
> - Ports on `Backend`: `portin` (`"HTTP in"`, `"payment webhook in"`, `"delivery webhook in"` with solid `-->` to `REST API`); `portout` (`"PSP out"`, `"Delivery out"`, `"SQL out"`).
> - Declare real `interface` elements and wire via lollipop/socket (no `..>` text labels):
>   - `WebUI --( IRestApi` | `"HTTP in" -() IRestApi`
>   - `WebUI --( IPaymentPage` | `PG -() IPaymentPage`
>   - `PG --( IPaymentWebhook` | `"payment webhook in" -() IPaymentWebhook`
>   - `ExtDS --( IDeliveryWebhook` | `"delivery webhook in" -() IDeliveryWebhook`
>   - `"PSP out" --( IPaymentsApi` | `PG -() IPaymentsApi`
>   - `"Delivery out" --( IDeliveryApi` | `ExtDS -() IDeliveryApi`
>   - `"SQL out" --( ISqlDriver` | `DB -() ISqlDriver`
>   - `SystemClock -() IClock`, required (`--(`) by all 6 domain services.
>
> 4. Internal Dependencies (`..>`, consumer -> provider):
> - Inside `Backend`: `REST API`, `package "Services"` (`AuthService`, `CatalogService`, `ReservationService`, `PaymentService`, `DeliveryService`, `ReviewService`, `SystemClock`), `DAL`.
> - `REST API ..>` all 6 domain services; `PaymentService ..> ReservationService, DeliveryService`; all 6 domain services `..> DAL`; `DAL ..> "SQL out"`; `PaymentService ..> "PSP out"`; `DeliveryService ..> "Delivery out"`.
> - No `provides ...` labels on consumers, no cycles, no arrows to the `Services` package border.
>
> 5. Notes (Traceability):
> - `REST API` (`/api/v1/*`, roles/`401`, in-memory queue `NFR-04`, webhook signatures `NFR-05`); `PaymentService` (`<= 50 000 UAH`, `graceExpiresAt` `ADR-0006`); `DAL` (`UUIDv7` `ADR-0000`, `3NF` `ADR-0002`, 8 entities: `User`, `Book`, `BookCopy`, `Reservation`, `Delivery`, `Payment`, `Receipt`, `Review`); `DB` (`UTC`, built-in TTL `ADR-0003`, no card data `NFR-05`); `SystemClock` (`ADR-0004`); `ExtDS` (push webhooks `ADR-0005`); `PG` (TLS 1.3 `NFR-05`).
>

> Verify that the resulting `.puml` compiles cleanly with PlantUML and inspect the rendered `.png` for overlaps or broken lines before finishing.
> Generate all artifacts in English.

## Контекст
- Файл: `Lab1/ERD.mmd` (commit: `563d5ee919d208ac8596f8873a0fcce13ccde830`)
- Файли: `Lab2/user-stories.md`, `Lab2/gherkin.md` (commit: `7541c38de1a8293b04ac8bbf6d14586b2577d34c`)
- Файли: `Lab3/scenario-1.puml`, `Lab3/adr/0006-payment-grace-period.md` (commit: `bf7279bcbc1059874b7553ec4dc01d553536eb5e`)
- Файл: `Lab4/spec.md` (commit: `9d1bc6c80b5fd4e7a68fbe899126c70c9939e5ed`
- Файл: `Lab5/artifacts/component-diagram.puml` (commit: `3e1c960eb3508a9a0e1ed7788adc44fce1e61227`)

## Очікуваний результат
- `Lab5/artifacts/component-diagram.puml` оновлено
- `Lab5/artifacts/component-diagram.png` оновлено

## Аудит результатів

- **Статус**: Не прийнято

- **Хеш коміту згенерованих артефактів**: `8b95008e986dc45f4eda3c77423bc1080928371b`

- **Згенеровані файли**:
- `Lab5/artifacts/component-diagram.puml`
- `Lab5/artifacts/component-diagram.png`

- **Огляд результатів**:
  - Зв'язки й нотація коректні - порти, `lollipop`/`socket`, внутрішні залежності, актори та межа `DimPenShelf` тепер відображаються правильно, і відповідають спеку.
  - Помилки в коментарях. `<= 50 000 UAH` і `graceExpiresAt +5m (ADR-0006)` знаходяться біля `Payment Gateway`, а мали б бути поруч з `PaymentService`, коментар біля `Delivery Service` (біля правого краю рендера).
  - Троши змістилось розташування елементів `Data Access Layer` опинився праворуч від `Services`, а не під ним, і `Web UI` з'їхав убік - схема вийшла заширокою.
  - Стрілки, що сходяться до `Data Access Layer`, ідуть занадто близько одна до одної, і ще частина ліній проходить крізь підписи.

- **Необхідні зміни**:
  - Перенести `<= 50 000 UAH` і `graceExpiresAt +5m (ADR-0006)` у нотатку `PaymentService` і перемістити нотатку `Delivery Service`, щоб її не обрізало.
  - Вирівняти шари вертикально (`Web UI` -> `REST API` -> `Services` -> `Data Access Layer` -> `DimPenShelf DB`).
  - Збільшити відстань між лініями (переважно біля входу в `Data Access Layer`) і відсунути зв'язки від підписів.

- **Висновок**: Логіка й зв'язки правильні, але потрібен ще промпт чисто косметичний, щоб виправити рендер.