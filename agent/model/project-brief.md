# Project Brief

Статус: публичная архитектурная память.

## Назначение
Этот файл объясняет архитектурные решения Agent Core. Он не заменяет `AGENTS.md`: обязательные правила поведения остаются в корневом файле.

## Для чего нужен template
Template создаётся как local-first knowledge system: Markdown vault, в котором LLM-агент безопасно читает, структурирует, связывает, проверяет и обновляет знания через approval-first protocol.

## Agent Core и Project Layer
Архитектура разделяет:

- `Agent Core` — переносимые правила работы: protocols, skills, boot, safety, ingest/query/lint, source governance, page/source/link rules, planning and logs.
- `Project Layer` — предметный контекст, выбранный пользователем. Project layers живут в `projects/<project_id>/`.

Agent Core должен оставаться пригодным для разных project layers и публичной публикации без project data.

Рабочая модель:

```text
one Agent Core -> many project layers
```

## Почему Agent Core отделён от Project Layers
Единая общая папка может работать для одного проекта, но становится хрупкой, когда тот же агент должен поддерживать разные роли или домены.

Разделение даёт:
- более понятный boot: сначала Agent Core, потом выбор проекта;
- более безопасные privacy boundaries;
- возможность публично распространять ядро без project data;
- единую агентскую идентичность для разных project layers.

## Текущий setup
Template предполагает:
- локальную папку как source of truth;
- Markdown-файлы как основной формат знаний;
- Codex app как основной интерфейс штатного режима; optional Execution Profiles определяют режим и роли, но не меняют фактический AI host;
- optional Obsidian для навигации человеком;
- optional host adapters для других AI hosts;
- optional platform adapters для Windows/POSIX/WSL/macOS; не входят в Boot Pack;
- отсутствие внешней automation без явного подтверждения.

## Почему local-first
Знания должны жить в читаемых локальных файлах, а не быть запертыми в одном чате, одной модели или одном cloud service.

Из этого следуют требования:
- переносимые файлы;
- человекочитаемая структура;
- явная работа с источниками;
- прозрачный change protocol;
- возможность позже перейти на другие инструменты.

## Почему logs scoped
Журналы часто содержат рабочий контекст. Поэтому текущая архитектура разделяет:

- Agent Core / infrastructure audit trail: `agent/logs/`;
- project-scoped logs: `projects/<project_id>/logs/`.

Top-level `logs/` не является active route публичного template.

## Почему planning единый
Agent Core / infrastructure идеи, открытые вопросы и будущие направления живут в `agent/planning.md`.

Project planning живёт внутри выбранного project layer:

- `projects/<project_id>/pending-items.md`;
- `projects/<project_id>/roadmaps/`;
- `projects/<project_id>/work-plans/`.

Это снижает риск смешать развитие агента и реальные данные проекта.

## Почему skills вынесены отдельно
`AGENTS.md` должен оставаться сравнительно коротким. Детальные процедуры живут в `.agents/skills/.../SKILL.md`, чтобы агент загружал только нужную procedure.

Protected skill-файлы меняются по отдельной replacement-процедуре, описанной в `agent/protocols/change-protocol.md`.

## Reference sources
См.:

- `agent/reference-sources.md` — рабочий reference index;
- `docs/reference-credits.md` — публичные credits и ссылки.
