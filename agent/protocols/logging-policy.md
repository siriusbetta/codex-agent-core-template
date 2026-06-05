# Logging policy

Статус: канонический файл политики логирования.

## Назначение
Этот файл является главным источником правил о том, какие события в какие журналы фиксировать.

Остальные protocols и skills могут напоминать о необходимости обновить logs, но не должны заново определять полную карту log routing. Если есть расхождение, приоритет у этого файла.

## Основные принципы
- Logs фиксируют историю действий, подтверждений, проверок и решений. Logs не заменяют content pages, source files или planning.
- Log routing определяется по scope: Agent Core / infrastructure, active project, output или mixed change.
- Одно событие подробно описывается в одном primary log. Другие logs, если нужны, дают короткую ссылку или краткую фиксацию без полного дублирования.
- Project facts, events, decisions и principles не пишутся в Agent Core / infrastructure logs как знания. Они фиксируются в профильных project pages, pending items, roadmaps или work plans выбранного project layer с источником и датой.
- Agent Core decisions и процедурные правила фиксируются в Agent Core scope.
- Исторические записи в logs не переписываются ради косметики. Пути и названия внутри таких записей сохраняются как audit history, если они не используются как текущие инструкции.
- В публичном шаблоне реальные файлы журналов могут отсутствовать. Агент создаёт нужный log-файл при первой подтверждённой записи.

## Активные маршруты

| Событие | Primary log |
|---|---|
| Подтверждённое изменение файлов Agent Core, root-control files, infrastructure или mixed change | `agent/logs/change-log.md` |
| Устойчивое архитектурное или процедурное решение Agent Core / infrastructure | `agent/logs/decision-log.md` |
| Read-only проверка, lint, replacement verification, link impact check | `agent/logs/lint-log.md` |
| Project/source ingest выбранного project layer | `projects/<project_id>/logs/ingest-log.md` |
| Подтверждённое изменение project content или project structure выбранного project layer, если это не Agent Core / root / infrastructure / mixed change | `projects/<project_id>/logs/ingest-log.md` |

`projects/<project_id>/...` в этой таблице означает шаблон после выбора active project, а не буквальный путь. Ты должен подставлять фактический `project_id` из `projects/index.md` или явного выбора пользователя.

## Scope-first структура
Активная структура журналов:

```text
agent/logs/
  README.md
  .gitkeep
  change-log.md      # создаётся при первой подтверждённой записи
  decision-log.md    # создаётся при первом подтверждённом решении
  lint-log.md        # создаётся при первой подтверждённой проверке

projects/<project_id>/logs/
  ingest-log.md      # единый рабочий журнал project layer: ingest, project content changes, project structure changes
  change-log.md      # создавать только отдельным осознанным решением при реальной необходимости
  lint-log.md        # создавать только при реальной необходимости
```

В этой структуре:
- Agent Core / infrastructure operational history живёт в `agent/logs/`.
- В публичном шаблоне `agent/logs/` может содержать только `README.md` и `.gitkeep`; заполненные журналы не поставляются.
- Project-specific logs живут в `projects/<project_id>/logs/`.
- Project `ingest-log.md` является единым рабочим журналом выбранного project layer для source ingest, project content changes и project structure changes.
- Project `change-log.md` и `lint-log.md` создаются только если есть реальная накопленная project-specific история, которую вредно держать в едином project journal, или если пользователь отдельно подтверждает разделение. До такого решения project `change-log.md` не заводится автоматически. Пустые журналы ради симметрии не создаются.

## Что не писать в logs
- Project knowledge вместо профильных project pages или source files.
- Полные тексты источников вместо `raw/` или content pages.
- Длинные выводы агента вместо точечной фиксации полезного результата.
- Дубли одной и той же записи в нескольких журналах.
- Project business decisions в Agent Core decision log.

## Mixed changes
Если одно действие затрагивает Agent Core и active project:
1. До изменения ты явно сообщаешь, что scope смешанный.
2. Пользователь должен подтвердить смешанное изменение.
3. Ты выбираешь primary log по главной причине действия.
4. Во вторичных logs допускается только короткая ссылка, если без неё аудит будет непонятен.
5. Project knowledge при этом не переносится в Agent Core logs.

## Status Snapshot
Для статуса ты читаешь только релевантные logs:
- текущие активные routes из этого файла;
- logs выбранного project layer, если вопрос касается project history;
- глубже читать logs только при запросе истории, аудита или реконструкции действий.

## Изменение структуры журналов
Будущие изменения структуры журналов выполняются отдельным подтверждённым пакетом: сначала создать и проверить целевой маршрут, затем обновить ссылки и status routes, и только после этого удалять выведенный из работы маршрут.

## Связанные страницы
- [[agent/protocols/boot-protocol|Boot protocol]]
- [[agent/protocols/change-protocol|Change protocol]]
- [[agent/protocols/status-and-planning-protocol|Status and planning protocol]]
- [[agent/protocols/lint-checklist|Lint checklist]]
- [[agent/model/structure|Vault structure]]
