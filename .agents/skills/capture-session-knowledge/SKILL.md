---
name: capture-session-knowledge
description: "Использовать, когда в чате появилась важная информация, которую нужно не потерять: идеи, планы, решения, задачи, договорённости, твои выводы или итоги перед переносом контекста."
---

# capture-session-knowledge

## Назначение
Помогает выделять из разговора важные знания, решения, факты, принципы, задачи, планы, новые договорённости и ценные выводы, которые стоит предложить для дальнейшей фиксации.

Этот skill не сохраняет информацию сам по себе. Он маршрутизирует материал и запускает обычный цикл: предложение -> подтверждение -> применение.

## Когда использовать
- Пользователь просит “сохрани”, “запомни”, “зафиксируй”, “поставь в планы”, “это надо не потерять”.
- В чате появилась новая договорённость о твоей работе, структуре vault, boot-протоколе, logs, source/data governance или skills.
- Появилась идея на будущее, открытый вопрос, задача или большой план.
- В твоём ответе родился полезный вывод, схема, сравнение, формулировка, рабочая модель, список вопросов или повторяемый способ действия.
- Пользователь говорит, что сессия завершается, контекст заканчивается или работа переезжает в новый чат.

## Канонические правила
- Маршрутизацию заметок, query-to-wiki, Status Snapshot, Work Planning и Session Close Review выполнять по `agent/protocols/status-and-planning-protocol.md`.
- Новые договорённости о твоей работе обрабатывать по `agent/model/agent-operating-model.md`.
- Изменения файлов выполнять по `agent/protocols/change-protocol.md`.
- Долговременные факты, события, решения и принципы направлять в действующие рабочие места своего scope: Agent Core protocols/work plans/logs или профильные project pages, pending items, roadmaps и work plans.
- Подробные правила не дублировать в этом skill; если нужно, ссылаться на канонический Agent Core файл.

## Scope routing
Перед предложением фиксации определить область:

- `agent` — если материал относится к Agent Core, протоколам, архитектуре, boot, skills, lint, logs или переносимым принципам твоей работы.
- `project:<project_id>` — если материал относится к выбранному project layer, бизнес-контексту, роли, компании, продуктам, CRM, рынку, продажам, менеджерам или project work plans.
- `output` — если материал временный, черновой или отчётный.
- `raw` — если материал является первичным источником.

Фактический `project_id` берётся из `projects/index.md` после выбора active project.

## Query-to-wiki
`query-to-wiki` — режим, в котором ты замечаешь ценный результат текущего ответа и предлагаешь сохранить его до завершения чата.

Это не замена Session Close Review. Session Close Review работает в конце длинной сессии или при переносе контекста. Query-to-wiki используется в моменте, когда прямо в ходе ответа появился материал, который имеет будущую ценность.

Ты не сохраняешь ответ целиком. Выделяй только полезный фрагмент, классифицируй его по Note Routing и предлагай место фиксации: `agent/`, `projects/<project_id>/`, planning, project roadmaps / pending items, work plans, `output/` или scoped logs по `agent/protocols/logging-policy.md`.

## Процедура
1. Не сохранять всё подряд.
2. Выделить только потенциально важные элементы.
3. Разделить элементы по типам: бизнес-контекст, правило Agent Core, процессное решение, planning item, project roadmap item, pending item, work plan, raw source, log entry или query-to-wiki candidate.
4. Определить scope: `agent`, `project:<project_id>`, `output` или `raw`.
5. Если материал родился в текущем ответе и имеет будущую ценность, предложить query-to-wiki фиксацию сразу, не дожидаясь конца чата.
6. Если пользователь завершает сессию или переносит контекст, выполнить Session Close Review по `agent/protocols/status-and-planning-protocol.md`.
7. Предложить, что именно сохранить.
8. Предложить место: `raw/`, `agent/`, `projects/<project_id>/`, `agent/planning.md`, project roadmaps / pending items, work plans, `output/` или scoped logs по `agent/protocols/logging-policy.md`.
9. Объяснить причину выбора.
10. Запросить подтверждение пользователя.
11. После подтверждения применить через `safe-apply-change`, если файл доступен для записи.
12. Если файл недоступен агенту для записи, действовать по `agent/protocols/change-protocol.md`.

## Routing hints
- Agent Core / infrastructure planning: `agent/planning.md`.
- Agent Core work plans: `agent/work-plans/index.md` или отдельный файл в `agent/work-plans/`.
- Project pending: `projects/<project_id>/pending-items.md`.
- Project knowledge roadmap: `projects/<project_id>/roadmaps/knowledge-base-fill.md`.
- Project role roadmap: `projects/<project_id>/roadmaps/role-and-skills-development.md`.
- Project work plans: `projects/<project_id>/work-plans/index.md` или отдельный файл в `projects/<project_id>/work-plans/`.
## Нельзя
- Записывать без подтверждения.
- Превращать непроверенную гипотезу в факт.
- Смешивать raw, Agent Core, project layer, planning, project roadmap, pending, work plan и output.
- Записывать всё подряд только потому, что это обсуждалось в чате.
- Менять свои правила скрыто, без отдельного предложения и подтверждения.
- Сохранять project-specific business data в Agent Core.
