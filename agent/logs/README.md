# Agent Logs

Статус: публичная заготовка.

`agent/logs/` — рабочий маршрут для журналов Agent Core / infrastructure:

- `change-log.md`;
- `decision-log.md`;
- `lint-log.md`.

Реальные журналы обычно содержат рабочий контекст и не должны попадать в публичный репозиторий шаблона. Этот README показывает только назначение папки.

В публичном шаблоне файлы `change-log.md`, `decision-log.md` и `lint-log.md` могут отсутствовать. Агент создаёт нужный файл журнала при первой подтверждённой записи.

Полная маршрутизация описана в [[agent/protocols/logging-policy|Logging policy]].
