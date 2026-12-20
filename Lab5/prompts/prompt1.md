# Ітерація 1:

## Промпт
> Read following files:
> `Lab5/spec.md`, `Lab1/ERD.mmd`, `Lab2/use-case-diagram.puml`, `Lab2/ears.md`, `Lab2/user-stories.md`, `Lab3/scenario-1.puml`–`scenario-4.puml`, `Lab3/adr/0006-payment-grace-period.md`, `Lab4/artifacts/uc-03-bpmn.bpmn`.
> Generate a valid UML Component Diagram in PlantUML based on `Lab5/spec.md`, save it to `Lab5/artifacts/component-diagram.puml`, and render it to `Lab5/artifacts/component-diagram.png`.

> Follow next requirements:
> - Use `skinparam componentStyle uml2`, `top to bottom direction`, and a clear `DimPenShelf` boundary (`Web UI`, `DimPenShelf Backend`, `DimPenShelf DB`) with actors (`Reader`, `Author`) and `<<external>>` systems (`Payment Gateway`, `Delivery Service`) outside.
> - Keep the exact horizontal structure inside `DimPenShelf Backend`: `REST API`, `package "Services"` (`AuthService`, `CatalogService`, `ReservationService`, `PaymentService`, `DeliveryService`, `ReviewService`, `SystemClock`), and `Data Access Layer` (8 entities from `ERD.mmd`). Use distinct aliases for internal `DeliveryService` and external `Delivery Service`.
> - Add boundary ports (`portin`: `HTTP in`, `payment webhook in`, `delivery webhook in` -> `REST API`; `portout`: `PSP out`, `Delivery out`, `SQL out`). Use `lollipop`/`socket` for ports, external systems, and `IClock`; use dashed dependencies (`..>`) inside layers with no cycles and no arrows to package borders.
> - Keep the layout clean with minimal crossings and exclude out-of-scope items (`EARS-11`, `OAuth`, `Email/SMS`, `Message Queue`, `CASHIER`, `CASH`, `POS_TERMINAL`).
> - Align with `Lab1/ERD.mmd` (`version`, `graceExpiresAt`, `UTC`, `UUIDv7`, `3NF`) and `ADR-0003`–`0006`.
> - Use 90 degree staight conecting lines

> Generate all artifacts in English.
> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab1/ERD.mmd` (commit: `563d5ee919d208ac8596f8873a0fcce13ccde830`)
- Файли: `Lab2/use-case-diagram.puml`, `Lab2/ears.md`, `Lab2/user-stories.md` (commit: `7541c38de1a8293b04ac8bbf6d14586b2577d34c`)
- Файли: `Lab3/scenario-1.puml`–`scenario-4.puml`, `Lab3/adr/0006-payment-grace-period.md` (commit: `bf7279bcbc1059874b7553ec4dc01d553536eb5e`)
- Файл: `Lab4/artifacts/uc-03-bpmn.bpmn` (commit: `4bacc4e1674fa43e04d0147fdf4c070f2687e926`)
- Файл: `Lab5/spec.md` (commit: `191df977dbbee873e16d34a564e41eaf0b5c040e`)

## Очікуваний результат
- `Lab5/artifacts/component-diagram.puml` створено
- `Lab5/artifacts/component-diagram.png` створено

## Аудит результатів

- **Статус**: Не прийнято

- **Хеш коміту згенерованих артефактів**: `3e1c960eb3508a9a0e1ed7788adc44fce1e61227` 

- **Згенеровані файли**:
- `Lab5/artifacts/component-diagram.puml`
- `Lab5/artifacts/component-diagram.png`

- **Огляд результатів**:
    - Зовсім не відмальовані порти. Усі зв'язки до `Payment Gateway`, `Delivery Service` і `DimPenShelf DB` ідуть напряму в обхід портів. -->
    - Відсутня нотація `lollipop` / `socket`: не оголошено жодного `interface`; замість `-()` і `--(` всюди використано звичайні пунктирні стрілки `..>`
    - Неправильний напрямок залежностей `RestApi ..> WebUI` (`IRestApi`) і `PaymentGateway ..> WebUI` розвернуті навпаки (має бути від споживача `Web UI` до постачальника).
    - `Reader` і `Author` не з'єднані з `Web UI`.
    - `DimPenShelf DB` зображено прямокутником (`component`), а не циліндром `database`.
    - Відсутній `skinparam linetype ortho` (немає ліній під 90°). До того ж у діаграмі всі лінії переплітаються і сходяться, що не читабельно.

- **Необхідні зміни**:
    - Видалити зовнішні дублікати `<<boundary>>`, перенести справжні `portin` (`HTTP in`, `payment webhook in`, `delivery webhook in`) і `portout` (`PSP out`, `Delivery out`, `SQL out`) на межу `DimPenShelf Backend`.
    - Оголосити реальні `interface` (`IRestApi`, `IPaymentPage`, `IPaymentWebhook`, `IDeliveryWebhook`, `IPaymentsApi`, `IDeliveryApi`, `ISqlDriver`, `IClock`) і з'єднати їх через `lollipop` / `socket` із портами, зовнішніми системами, `SystemClock` та `Web UI` у правильному напрямку.
    - Замінити `DimPenShelf DB` на циліндр, прибрати зайві обгортки й `<<Reader>>` / `<<internal>>`, згорнути `Data Access Layer` в один компонент (перелік 8 сутностей - в описі/нотатці) та з'єднати `Reader` із `Web UI` і `Payment Gateway`.
    - Залишити пунктирні стрілки `..>` лише для внутрішніх залежностей усередині шарів (з коректними підписами або без слова `provides` від споживача) і додати `skinparam linetype ortho`.
