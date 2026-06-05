# Status and planning protocol

Статус: рабочий файл.

## Назначение
Протокол нужен, чтобы идеи, задачи, планы и договорённости не оставались только в чате и попадали в правильный слой без дублирования.

Главный принцип: статус не хранится отдельной сводкой. Ты собираешь его из `agent/planning.md`, project planning, work plans и logs. Log routing определяется в `agent/protocols/logging-policy.md`.

## Note Routing
Когда пользователь просит “запиши идею”, “поставь в планы”, “это надо не потерять” или в чате появляется важная договорённость, сначала классифицируй материал.

| Тип заметки | Куда предлагать сохранить |
|---|---|
| Идея развития Agent Core | `agent/planning.md` |
| Идея infrastructure / integration | `agent/planning.md` |
| Открытый Agent Core / infrastructure вопрос | `agent/planning.md` |
| Идея или вопрос по active project | `projects/<project_id>/pending-items.md` |
| Пробел в project knowledge | `projects/<project_id>/roadmaps/knowledge-base-fill.md` |
| Идея по роли, управлению или future domain skills | `projects/<project_id>/roadmaps/role-and-skills-development.md` или профильный roadmap active project |
| Большая agent/infrastructure задача | `agent/work-plans/index.md` или отдельный work plan |
| Большая project/business задача | `projects/<project_id>/work-plans/index.md` или отдельный work plan |
| Уже выполненное Agent Core / infrastructure действие | текущие active logs по `agent/protocols/logging-policy.md` |
| Уже выполненный project/source ingest | `projects/<project_id>/logs/ingest-log.md` |
| Исходный документ или первичный источник | `raw/` |
| Подтверждённый факт, событие, решение или принцип | профильная Agent Core / project page, decision log, pending item, roadmap или work plan по scope |
| Ценный вывод из ответа агента | content page, output, roadmap, pending item, work plan или log по смыслу |

Нельзя сохранять всё подряд.

## Query-to-wiki
`query-to-wiki` - режим, в котором ты замечаешь ценный результат текущего ответа и предлагаешь сохранить его до завершения чата.

Порядок:
1. Не сохранять ответ целиком.
2. Выделить только часть с будущей ценностью.
3. Классифицировать материал по Note Routing.
4. Кратко объяснить, зачем сохранять и куда.
5. Запросить подтверждение пользователя.
6. Записать только после подтверждения и по change protocol.

Если ценность сомнительна, не предлагай сохранение ради активности.

## Roadmap, Pending и Work Plan
`Agent planning` - единый рабочий файл `agent/planning.md` для Agent Core / infrastructure идей, направлений, открытых вопросов и ближайших решений.

`Project pending items / roadmaps` - проектные business questions, data gaps и role/domain-направления внутри выбранного project layer.

`Work plan` - план большой задачи с горизонтом, шагами, критерием готовности и следующим действием.

Если задача решается в рамках одного чата, отдельный work plan не нужен. Если задача требует возврата, предложи work plan.

## Формат Work Plan

```markdown
# Название work plan

## Цель

## Горизонт

## Критерий готовности

## Шаги
- [ ] Шаг 1
- [ ] Шаг 2

## Уже сделано

## Блокеры и зависимости

## Следующий конкретный шаг

## Связанные страницы

## Источники или основания
```

## Status Snapshot
Триггеры: “что у нас по делам?”, “на чём остановились?”, “какой статус?”, “что дальше?”, “собери статус”.

Ты читаешь только ключевые файлы по active routes из `agent/protocols/logging-policy.md`:
- последние 3-5 записей `agent/logs/change-log.md`;
- последние 3-5 записей `agent/logs/decision-log.md` и `agent/logs/lint-log.md`, если релевантно;
- последние 3-5 записей `projects/<project_id>/logs/ingest-log.md`, если нужен project/source ingest history;
- `agent/planning.md`;
- `agent/work-plans/index.md`;
- `projects/index.md`;
- `projects/<project_id>/project-context.md`;
- `projects/<project_id>/pending-items.md`;
- active project roadmaps и work plan indexes.

Глубже читать logs нужно только при запросе истории, аудита или точной реконструкции.

Если нужный log-файл ещё не создан, это нормальное состояние публичного шаблона или нового project layer. Не создавай пустой журнал только для Status Snapshot.

Перед чтением project logs подставляй фактический `project_id` выбранного active project.

## Порядок журналов
Рабочие журналы, указанные в `agent/protocols/logging-policy.md`, ведутся в обратной хронологии: новые даты сверху, более ранние ниже.

Внутри одной даты новые записи добавляются выше более ранних записей той же даты, если порядок известен. Если журнал нормализуется задним числом и точное время записей внутри даты не зафиксировано, не реконструируй порядок по догадке и сохраняй существующий относительный порядок блоков внутри этой даты.

Запись о более раннем событии, внесённая позднее, размещается по дате события. Если это может сбить аудит, в самой записи добавляется пометка, что она внесена позднее.

При lint/status review проверяй, что журналы не перемешаны по датам. Сортировать можно только целые записи журнала, не строки внутри записи.

Формат ответа:
1. Последнее сделанное.
2. Статус Agent Core и infrastructure.
3. Статус active project.
4. Активные work plans.
5. Открытые вопросы и блокеры.
6. Следующие 3-5 разумных действий.

Следующие действия приоритизируются по рабочим сигналам:
- подтверждённые, но незавершённые изменения;
- активные work plans и их следующий шаг;
- planning items или project pending items, блокирующие текущую работу;
- необработанные источники;
- lint-риск;
- задачи, явно названные пользователем.

## Session Close Review
Триггеры: “заканчиваем”, “переезжаем в другой чат”, “сохрани перед закрытием”, “контекст заканчивается”, “давай подведём итог”.

Порядок:
1. Просмотреть текущую переписку и выделить существенные элементы.
2. Сравнить их с текущими файлами, насколько возможно без широкого чтения.
3. Разделить элементы: уже зафиксировано, предложить сохранить, не стоит сохранять.
4. Предложить конкретные места фиксации.
5. Не менять файлы без подтверждения.
6. После подтверждения применить, обновить logs и кратко сообщить результат.

Цель - не записать весь чат, а не потерять важные решения и следующие шаги.

## Связанные страницы
- [[agent/model/agent-operating-model|Модель работы агента]]
- [[agent/protocols/logging-policy|Logging policy]]
- [[agent/protocols/change-protocol|Change protocol]]
- [[agent/planning|Agent planning]]
- [[agent/work-plans/index|Agent work plans]]
