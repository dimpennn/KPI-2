# Ітерація 3:

## Промпт
> Read following files:
> Read `Lab4/artifacts/process.bpmn` and `Lab4/spec.md`.
> Refactor and update `Lab4/artifacts/process.bpmn` based on the Iteration 2 audit feedback, save the result as `Lab4/artifacts/uc-03-bpmn.bpmn` (removing the old `process.bpmn` / `process.png`), and render it to `Lab4/artifacts/uc-03-bpmn.png`.

> Follow next requirements:
> 1. Fix Layout & Eliminate Overlaps (BPMN DI):
>    - Widen the pool (`DimPenShelf System`) to ~`2800px` and lay out phases strictly left-to-right in chronological order so no tasks, gateways, or text labels overlap (specifically in the `Backend` lane).
>    - Route all `sequenceFlow` and `messageFlow` lines orthogonally (90-degree bends) along empty corridors so no line passes through shapes (such as `FetchReservation` and `CreateDelivery` in `Database`) or text labels.
>    - Shorten overly long task labels (e.g., `ACID Tx: Finalize Rental & Issue Receipt`) so text fits cleanly inside task boxes.
> 2. Fix BPMN 2.0 Notation & Spec Alignment:
>    - Ensure paired `Exclusive Gateway` merges before tasks and end events: merge optional delivery branches (`Delivery Selected?`) via a converging `Exclusive Gateway` before `Create Payment Session`, and merge `No Delivery (Pickup)` and `Receive Physical Parcel` via a converging `Exclusive Gateway` before `EndEvent_Success` (only one incoming flow into `EndEvent_Success`).
>    - Change `Receive Physical Parcel` from `userTask` to `manualTask`.
>    - Add an `Event-Based Gateway` after `3D Secure` waiting for either the payment `webhook` (`Intermediate Catching Message Event`) or `graceExpiresAt` expiration (`Intermediate Catching Timer Event` leading to `Payment=FAILED`, `Reservation=EXPIRED`, `BookCopy=AVAILABLE`, and `Frontend` timeout message).
>    - Include `Database` update (`Payment=FAILED`) on declined authorization and `Frontend` error/redirect tasks (`Redirect to /login` on `401`, error screens on `410 Gone` / failed payment / validation block).
>    - Add `DataObjectReference` elements (`Reservation`, `Payment`, `Receipt`, `Delivery`, `BookCopy`) associated with the relevant tasks.

> Generate all artifacts in English.
> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab4/spec.md` (commit: `9d1bc6c80b5fd4e7a68fbe899126c70c9939e5ed`)
- Файл: `Lab4/artifacts/process.bpmn` (commit: `cfd3318f30cafc0c4b27f2160138d58d0a0b7d0a`)

## Очікуваний результат
- `Lab4/artifacts/uc-03-bpmn.bpmn`
- `Lab4/artifacts/uc-03-bpmn.png`

## Аудит результатів

- **Статус**: 

- **Хеш коміту згенерованих артефактів**: 

- **Згенеровані файли**:
- 

- **Огляд результатів**:
    - 

- **Необхідні зміни**:
    - 

- **Висновок**: