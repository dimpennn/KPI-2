# Ітерація 3:

## Промпт
> Read `Lab5/artifacts/component-diagram.puml` and make cosmetic layout and note fixes only - do NOT change any components, ports, interfaces, or dependency logic. Regenerate `Lab5/artifacts/component-diagram.png`.
>
> Fix the following issues from the Iteration 2 audit:
> - Notes: Move `<= 50 000 UAH` and `graceExpiresAt +5m (ADR-0006)` from `Payment Gateway` to a note attached to `PaymentService` (keep `TLS 1.3, 3DS (NFR-05)` on `Payment Gateway`). Move the `Delivery Service` note (`Push webhooks (ADR-0005)`) to the `bottom` or `left` of `Delivery Service` so it is not clipped at the right edge. Keep the `Single UTC source (ADR-0004)` note directly attached to `SystemClock`.
> - Vertical alignment: Force a narrower, strictly vertical stack (`Web UI` -> `REST API` -> `Services` -> `Data Access Layer` -> `DimPenShelf DB`) using hidden links (`-[hidden]down-`) so `Data Access Layer` sits directly *below* `Services` (not to its right) and `Web UI` stays centered above `DimPenShelf Backend`.
> - Line spacing & labels: so the 6 dashed arrows entering `Data Access Layer` are clearly separated. Adjust `IClock` placement and add spacing so lines do not pass through text, or `IPaymentPage` labels.

> Generate all artifacts in English.
> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab5/spec.md` (commit: `191df977dbbee873e16d34a564e41eaf0b5c040e`)
- Файл: `Lab5/artifacts/component-diagram.puml` (commit: `8b95008e986dc45f4eda3c77423bc1080928371b`)

## Очікуваний результат
- `Lab5/artifacts/component-diagram.puml`
- `Lab5/artifacts/component-diagram.png`

## Аудит результатів

- **Статус**: Прийнято

- **Хеш коміту згенерованих артефактів**: `dd8b5d0c893bf838fbe2129b0580f273921cfcd2`

- **Згенеровані файли**:
- `Lab5/artifacts/component-diagram.puml`
- `Lab5/artifacts/component-diagram.png`

- **Огляд результатів**:
  - Усі зауваження попередньої ітерації виправлено, логіку компонентів, портів, `lollipop`/`socket` інтерфейсів та залежностей збережено без змін.
  - Нотатки розміщено коректно: `<= 50 000 UAH` і `graceExpiresAt +5m ` підключено до `PaymentService`, нотатку `Push webhooks` винесено над `Delivery Service` (правий край більше не обрізається), а `Single UTC source` прив'язано до `SystemClock`.
  - Шари вирівняно вертикально: `Data Access Layer` розташовано безпосередньо під `Services`, `Web UI` вирівняно над `DimPenShelf Backend`.
  - Збільшено відступи між елементами та лініями: 6 стрілок, що входять у `Data Access Layer`, чітко розділені, зв'язки більше не перекривають підписи портів та інтерфейсів (`IClock`, `ISqlDriver`, `IPaymentPage`).

- **Висновок**: Діаграма компонентів повністю відповідає `Lab5/spec.md`, попереднім моделям `Lab1`–`Lab4` та `ADR-0000`–`0006` і коректно рендериться.