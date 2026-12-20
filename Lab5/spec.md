# Архітектура (Component Diagram)

## Намір
Побудувати UML Component Diagram для **DimPenShelf**.
Підхід - **горизонтальний**
Зовнішні зв'язки мають бути через порти.

## Актори
- **`Reader`** - бронювання, оплата, доставка, видача, відгуки, взаємодіє з `Web UI`, `3D Secure`.
- **`Author`** - успадковує `Reader` і ще додає книги й дивиться статистику читань.

## Межа системи `DimPenShelf`

### 1. Клієнтський рівень
- **`Web UI`** - фронтенд у браузері:
  - вхід, авторизація, редірект на `/login` при `401`;
  - відобращення каталогу, пошук, статуси примірників і відгуки;
  - кабінет автора (додавання книг, статистика читань);
  - бронювання, валідація (блокування форми якщо `>= 3` спроб), редірект на `Payment Page`;
  - очікування, `Receipt`, помилки (`Gone`, відмова, таймаут, повернення), трекінг посилок.

### 2. Бекенд (`DimPenShelf Backend`)
- **`REST API`** - єдина вхідна точка для `Web UI` та зовнішніх вебхуків: роутинг `/api/v1/*`, перевірка сесії й ролей (`READER`, `AUTHOR`, інакше `401`), черга навантаження, прийом вебхуків оплати й доставки з перевіркою підпису.
- Порти: вхідні (HTTP in, payment webhook in, delivery webhook in -> REST API); вихідні (PSP out, Delivery out, SQL out).

- **Пакет `Services`:**
  - **`AuthService`** - `password_hash`, сесії та ролі.
  - **`CatalogService`** - пошук, примірники, книги, статистика автора.
  - **`ReservationService`** - бронь, TTL (`UTC`), `version`, `Receipt`, скасування, видача.
  - **`PaymentService`** - `graceExpiresAt`, вебхуки, повернення.
  - **`DeliveryService`** - розрахунок ціни й часу доставки, ТТН, статуси доставки.
  - **`ReviewService`** - CRUD відгуків, виділення відгуків автора книги.
  - **`SystemClock`** - реалізація ін'єктованого `Clock` (`UTC`, `ADR-0004`).

- **`Data Access Layer`** - єдиний рівень доступу до БД. Інкапсулює запити до всіх 8 сутностей `ERD.mmd`: `User`, `Book`, `BookCopy`, `Reservation`, `Delivery`, `Payment`, `Receipt`, `Review`.

### 3. Сховище даних
- **`DimPenShelf DB`** - БД для 8 сутностей `ERD.mmd`).

## Зовнішні системи (`<<external>>`)
- **`Payment Gateway`** - зовнішній платіжний шлюз `Payments API`, `Payment Page (3D Secure)`, `Payment Webhook`.
- **`Delivery Service`** - зовнішній сервіс служби доставки `Delivery API`, `Delivery Webhook`.

## Основні інтерфейси (Provided / Required)
- `Web UI` -> requires `IRestApi` <- provided by `REST API`.
- `Web UI` -> requires `IPaymentPage` (`3D Secure`) <- provided by `Payment Gateway`.
- `Payment Gateway` -> requires `IPaymentWebhook` <- provided by `REST API`.
- `Delivery Service` -> requires `IDeliveryWebhook` <- provided by `REST API`.
- `PaymentService` -> requires `IPaymentsApi` <- provided by `Payment Gateway`.
- `DeliveryService` -> requires `IDeliveryApi` <- provided by `Delivery Service`.
- `Data Access Layer` -> requires `ISqlDriver` <- provided by `DimPenShelf DB`.
- Доменні сервіси -> require `IClock` <- provided by `SystemClock`.
- Внутрішні залежності (пунктирною стрілкою, без циклів): `REST API` -> сервіси; `PaymentService` -> `ReservationService`, `DeliveryService`; сервіси -> `Data Access Layer`.

## Out of Scope
- `EARS-11` додавання примірників у бажане і ведення списку прочитаних книг.
- OAuth і Email/SMS.
- Роль CASHIER і окремі методи оплати CASH, POS_TERMINAL

## Критерії прийому
- `Lab5/artifacts/component-diagram.puml` та читабельний рендер `.png`.
- Чітка межа `DimPenShelf`, актори й `<<external>>` компоненти розташовані ззовні.
- Порти на межах, `lollipop`/`socket` на портах і `IClock`, пунктирні стрілки у шарах.
- Відповідність до `Lab1`–`Lab4` та `ADR-0000`–`0006`.