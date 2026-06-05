# Agent Planning

Статус: public template.

## Назначение
Этот файл является единым рабочим местом для Agent Core / infrastructure planning: идей, открытых вопросов, будущих улучшений и ближайших решений.

Project-specific pending items, roadmaps и work plans живут внутри выбранного project layer.

## Как использовать
- Не записывать идеи автоматически.
- Сначала классифицировать scope: Agent Core, Infrastructure, active Project Layer или Output.
- Записывать только после `PROPOSE -> APPROVE -> APPLY`.
- Не превращать planning в журнал действий: выполненные изменения фиксируются по `agent/protocols/logging-policy.md`.

## Agent Core / Infrastructure Ideas
- Улучшать boot, task routing, source governance и lint только после реального использования.
- Добавлять integrations, scripts, MCP или external services только как optional future work после отдельного решения пользователя.
- Поддерживать public template стерильным: без project data, raw sources, real logs, output artifacts и private history.

## Open Questions
- Какие host adapters действительно нужны пользователю.
- Нужен ли synthetic example project или достаточно `projects/_template/`.
- Нужны ли дополнительные языковые версии документации.

## Active Work Plans
- [[agent/work-plans/index|Agent work plans]]

## Related
- [[agent/protocols/status-and-planning-protocol|Status and planning protocol]]
- [[agent/protocols/logging-policy|Logging policy]]
- [[agent/model/agent-vs-project|Agent vs Project]]
