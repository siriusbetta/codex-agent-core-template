# Главный индекс

Этот vault является рабочей knowledge system для Agent Core и выбираемых project layers.

Root index - это верхний навигационный уровень vault. Он не является картой внутренних страниц всех проектов.

## Agent Core
- [[agent/start-here|Start-here]] - optional orientation pointer
- [[agent/index|Agent Core index]]
- [[agent/protocols/boot-protocol|Boot protocol]]
- [[agent/planning|Agent planning]]
- [[agent/work-plans/index|Agent work plans]]

## Projects
- [[projects/index|Projects index]]

Active project выбирается через `projects/index.md`. После выбора проекта агент читает `projects/<project_id>/project-context.md` и дальше углубляется только по задаче.

## System Zones
- `raw/` - исходники и source assets; не читается на boot и не является рабочим content layer.
- `output/` - временные результаты, отчёты и подготовленные артефакты.
- `.archive/` - локальный архив вне active workflow; не используется как источник текущих правил или project data без отдельного запроса.

## Logs
- [[agent/logs/README|Agent logs placeholder]]

Project-scoped logs живут внутри выбранного project layer: `projects/<project_id>/logs/`.

## Связанные страницы
- [[README|README]]
- [[AGENTS|AGENTS]]
- [[agent/model/structure|Структура vault]]
- [[agent/model/agent-vs-project|Agent Core and Project Layer]]
