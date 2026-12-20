# Ітерація 1:

## Промпт
> Read following files:
> `Lab4/spec.md`, `Lab1/ERD.mmd`, `Lab2/user-stories.md`, `Lab2/gherkin.md`, `Lab3/scenario-1.puml`, `Lab3/adr/0006-payment-grace-period.md`.
> Generate a valid BPMN 2.0 XML diagram based on `Lab4/spec.md` and save it to `Lab4/artifacts/process.bpmn`, then render it to `Lab4/artifacts/process.png`.

> Follow next requirements:
> - Structure the collaboration with one white pool (`DimPenShelf`) containing 4 horizontal lanes (`Reader`, `Frontend`, `Backend`, `Database`) and two external black-box pools (`Payment Gateway`, `Delivery Service`).
> - Use `messageFlow` exclusively for cross-pool communication (`Payment Gateway` and `Delivery Service`), and `sequenceFlow` within the `DimPenShelf` pool.
> - Type all tasks properly (`User Task`, `Manual Task`, `Service Task`) without using `Script Task` or `Business Rule Task`, and include valid layout coordinates so the diagram opens cleanly in `bpmn.io` / `Camunda Modeler` without overlapping elements.
> - Align all entities, attributes, enum statuses, UTC checks, and optimistic locking (`version`) with `Lab1/ERD.mmd` and `Lab3`.

> Generate all artifacts in English.
> If there are any uncovered questions, then ask about them.

## Контекст
- Файл: `Lab1/ERD.mmd` (commit: `563d5ee919d208ac8596f8873a0fcce13ccde830`)
- Файли: `Lab2/user-stories.md`, `Lab2/gherkin.md` (commit: `7541c38de1a8293b04ac8bbf6d14586b2577d34c`)
- Файли: `Lab3/scenario-1.puml`, `Lab3/adr/0006-payment-grace-period.md` (commit: `bf7279bcbc1059874b7553ec4dc01d553536eb5e`)
- Файл: `Lab4/spec.md` (commit: `9d1bc6c80b5fd4e7a68fbe899126c70c9939e5ed`)

## Очікуваний результат
- `Lab4/artifacts/process.bpmn` створено
- `Lab4/artifacts/process.png` не створено

## Аудит результатів

- **Статус**: Не прийнято

- **Хеш коміту згенерованих артефактів**: `cfd3318f30cafc0c4b27f2160138d58d0a0b7d0a`

- **Згенеровані файли**:
- `Lab4/artifacts/process.bpmn` 

- **Огляд результатів**:
    - Рендер відсутній взагалі, навіть вручну рендер не створюється, через помилки у файлі.
    - Відсутні всі `bpmndi:BPMNEdge` для всіх `sequenceFlow` та `messageFlow` - всі зв'язки у файлі повністю пропущено

- **Необхідні зміни**:
    - Додати валідні `bpmndi:BPMNEdge` та щонайменше двома `<di:waypoint>` для кожного `sequenceFlow` і `messageFlow`, щоб файл відкривався та рендерився.
