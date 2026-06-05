---
name: create-domain-section
description: "Использовать, когда появляется новый смысловой домен знаний, раздел Agent Core или business/project section, которого ещё нет в выбранном layer."
---

# create-domain-section

## Назначение
Помогает аккуратно добавлять новые разделы без самовольного разрастания структуры.

## Когда использовать
- Появился новый крупный домен знаний.
- Существующих разделов Agent Core или active project layer недостаточно.
- Пользователь передал материал, который требует отдельного раздела.
- Нужен новый повторяемый business/project раздел для выбранного project layer.

## Scope routing
Перед предложением раздела определить scope:
- Agent Core section — относится к модели агента, protocols, skills, planning, work plans, reference sources.
- Project section — относится к выбранному project layer: компания, роль, цели, продукты, продажи, CRM, рынок, конкуренты, маркетинг, управление, playbooks или новый business domain.
- Raw/source section — относится к исходникам и должен жить в `raw/`, а не в content layer.
- Output section — временный результат и не должен становиться постоянным разделом без отдельного решения.

Фактический `project_id` берётся из `projects/index.md` после выбора active project.

## Target paths
- Agent Core sections: `agent/<section>/` only if это действительно часть постоянной агентской сущности.
- Project sections: `projects/<project_id>/<section>/`.
- Raw sources: `raw/sources/<source-name>/` или другой согласованный raw path.
- Output: `output/`.

Новые project roles or business domains должны создаваться внутри выбранного project layer, а не в Agent Core.

## Процедура
1. Объяснить, почему нужен отдельный раздел.
2. Определить scope: Agent Core, active project, raw/source или output.
3. Проверить, нельзя ли использовать уже существующий раздел.
4. Предложить название папки и базовую структуру.
5. Показать связи с уже существующими разделами.
6. Указать, какие индексы нужно обновить.
7. Сформировать предложение изменения через `propose-file-change`.
8. Создать раздел только после подтверждения пользователя.
9. После создания обновить релевантные index/hub files and logs.

## Index updates
Для Agent Core section обычно проверить:
- `agent/index.md`;
- профильный index/hub в `agent/model/`, `agent/protocols/`, `agent/planning.md`, `agent/work-plans/` или `agent/skills-index.md`;
- `agent/model/structure.md`, если меняется сама структура Agent Core.

Для project section обычно проверить:
- `projects/<project_id>/project-context.md`;
- `projects/<project_id>/README.md`;
- профильный domain `index.md`;
- project roadmap or pending items, если раздел создан из gap.

Для raw/source section обычно проверить:
- source folder structure;
- `projects/<project_id>/logs/ingest-log.md` после подтверждённого project/source ingest;
- source card; отдельный `source-notes.md` нужен только если нет другого Markdown-паспорта raw-источника или требуется файл спорных мест / служебных примечаний.

## Пример
Если пользователь добавил новый project-specific process, можно предложить раздел внутри выбранного project layer, например `projects/<project_id>/<domain>/<section>/` после подстановки фактического `project_id`, но нельзя создавать его без подтверждения.

Если пользователь добавил новый Agent Core protocol, можно предложить `agent/protocols/<protocol-name>.md`, но только если это правило агента, а не project-specific practice.

## Нельзя
- Создавать разделы самовольно.
- Заполнять раздел вымышленными данными.
- Копировать архитектуру из архивных или соседних проектов без явного разрешения.
- Создавать project/business разделы в Agent Core.
