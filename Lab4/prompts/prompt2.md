# Ітерація 2:

## Промпт
> Read `Lab4/artifacts/process.bpmn` and `Lab4/spec.md`.
> Fix the BPMN DI layout section (`bpmndi:BPMNDiagram`) in `Lab4/artifacts/process.bpmn` so the file opens and renders cleanly in `bpmn.io` / `Camunda Modeler` without errors.

> Follow next requirements:
> 1. Add a valid `<bpmndi:BPMNEdge>` element with at least two `<di:waypoint>` coordinates for EVERY `<sequenceFlow>` and `<messageFlow>` defined in the file.
> 2. Keep the existing process logic unchanged for now — focus strictly on valid BPMN 2.0 DI rendering.

> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab4/spec.md` (commit: `9d1bc6c80b5fd4e7a68fbe899126c70c9939e5ed`)
- Файл: `Lab4/artifacts/process.bpmn` (commit: `cfd3318f30cafc0c4b27f2160138d58d0a0b7d0a`)

## Очікуваний результат
- `Lab4/artifacts/process.bpmn` створено
- `Lab4/artifacts/process.png` створено

## Аудит результатів

- **Статус**: Не прийнято 

- **Хеш коміту згенерованих артефактів**: `9f118eb5ed925c28a37047b83be22acf42369deb`

- **Згенеровані файли**: 
- `Lab4/artifacts/process.bpmn`
- `Lab4/artifacts/process.png`

- **Огляд результатів**:
    - `process.png` тепер згенеровано, також рендер в онлайн-редакторах успішно відкриває схему.
    - **Візуальні проблеми нашарування:**
    - У центральній частині лейна `Backend` критично накладаються елементи та підписи.
    - Діагональні та вертикальні стрілки проходять прямо крізь інші блоки та шлюзи замість ортогонального маршруту по вільних коридорах.
    - У лейні `Database` стрілка `Flow_ToRedirect` проходить по центру через `FetchReservation` і `CreateDelivery`.
    - Довгий текст у задачі `ACID Tx: Payment=AUTHORIZED, Res=PAID, Book=IN_USE, Receipt` виходить за межі рамки блоку.
  - **Невідповідність `spec.md`:**
    - Неправильний тип задачі для отримання фізичної посилки (`Receive Physical Parcel` позначено як `User Task` замість `Manual Task`).
    - Відсутня подія таймера (`Intermediate Catching Timer Event`) для автоматичного скасування бронювання при спливі `graceExpiresAt`, а також відсутні `Data Objects` (`Reservation`, `Payment`, `Receipt`, `Delivery`, `BookCopy`).
    - При відмові оплати (`Flow_PaymentAuthNo`) та помилці валідації/авторизації немає кроків оновлення статусу `Payment` → `FAILED` у `Database` та відображення повідомлення про помилку чи редіректу на `/login` у лейні `Frontend`.

- **Необхідні зміни**:
    - Розширити пул `DimPenShelf System` по горизонталі та вибудувати сітку зліва направо так, щоб всі елементи мали вдосталь простору і не нашаровувалися.
    - Перевести всі з'єднання на ортогональні (`waypoints` під кутом 90°) без перетину блоків і з достатніми відступами для підписів шлюзів; скоротити текст усередині блоку `ACID Tx`.
    - Виправити нотаційні помилки: додати парні зливальні `Exclusive Gateway`, змінити `Receive Physical Parcel` на `Manual Task`, додати `Event-Based Gateway` із `Timer Event` (`graceExpiresAt` TTL), відобразити оновлення статусів у `Database` та рендер помилок/редіректів у `Frontend`, а також додати `Data Objects` для основних сутностей.
    - Перегенерувати `Lab4/artifacts/process.bpmn` та `Lab4/artifacts/process.png` також замінивши їхні назви на uc-03-bpmn.bpmn, uc-03-bpmn.png.
    - Дві різні гілки одного Exclusive Gateway мають зводитися перед кінцевою подією спеціальним зливальним ромбом і вже з нього виходить одна стрілка до кінцевої події.