---
name: update-roadmaps
description: "Использовать для поддержки Agent planning, project roadmaps, project pending items, открытых вопросов и долгих work plans."
---

# update-roadmaps

## Назначение
Поддерживает planning items, project roadmaps, project pending items и work plans будущего развития Agent Core, инфраструктуры и выбранного project layer.

## Канонические правила
- Маршрутизацию идей, pending items и work plans выполнять по `agent/protocols/status-and-planning-protocol.md`.
- Подробные правила не дублировать в этом skill.

## Scope routing
Перед изменением определить scope:
- Agent Core — развитие самого агента, его правил, protocols, skills, boot, safety и структуры.
- Infrastructure — Git, GitHub, qmd, MCP, локальный поиск, автоматизация, integrations и tooling.
- Project — выбранный project layer, проектная роль и business backlog.
- Output — временные результаты и отчёты, которые не должны попадать в planning или roadmap.

Фактический `project_id` берётся из `projects/index.md` после выбора active project.

## Файлы

### Agent Core / Infrastructure
- `agent/planning.md` — единый рабочий файл для Agent Core / infrastructure идей, открытых вопросов, ближайших решений, future directions и later / parking lot items.
- `agent/work-plans/index.md` — долгие agent/infrastructure work plans.

### Project
- `projects/<project_id>/roadmaps/knowledge-base-fill.md` — данные, которые нужно добавить в project knowledge base.
- `projects/<project_id>/roadmaps/role-and-skills-development.md` — навыки, компетенции и развитие выбранной роли.
- `projects/<project_id>/pending-items.md` — ожидающие business data и project questions.
- `projects/<project_id>/work-plans/index.md` — долгие project/business work plans.

## Как выбирать место
- Agent planning — идея, открытый вопрос, future direction, ближайшее решение или later item по Agent Core / infrastructure.
- Project roadmap — направление будущего развития selected project layer, его базы знаний или роли.
- Pending item — открытый вопрос, хвост, ожидаемые данные или ближайшее нерешённое действие внутри selected project layer.
- Work plan — большая цель с горизонтом, шагами, критерием готовности и следующим конкретным шагом.
- Logs — уже выполненное действие.
- Raw — первичный источник данных.
- Устойчивое знание — потенциальный факт, событие, решение или принцип, который нужно сохранить в действующем рабочем месте своего scope с источником и подтверждением.

## Процедура
1. Классифицировать новую задачу или идею как Agent Core, Project, Infrastructure или Output.
2. Определить тип записи: planning item, project roadmap item, project pending item, work plan, log entry, raw source или устойчивое знание для профильной рабочей страницы.
3. Если задача смешивает Agent Core и Project, разделить её на отдельные предложения или явно запросить подтверждение на смешанное изменение.
4. Выбрать подходящий файл.
5. Предложить точечное изменение.
6. Не менять planning, project roadmap, pending item или work plan без подтверждения пользователя.
7. После подтверждения обновить файл и `agent/logs/change-log.md`.

## Устойчивые знания
Если элемент является устойчивым фактом, событием, решением или принципом:
- не записывать его в planning или roadmap только ради хранения;
- выбрать scope: Agent Core / infrastructure или `project:<project_id>`;
- для Agent Core предложить профильный protocol/model/work plan/log по `agent/protocols/logging-policy.md`;
- для project layer предложить профильную project page, pending item, roadmap или work plan;
- указать источник, дату/актуальность, уровень уверенности и возможные конфликты.

## Обязательные ограничения
- Git — только после отдельного решения пользователя.
- GitHub private remote — только после отдельного решения пользователя и проверки конфиденциальности.
- MCP, qmd, локальный поиск, автоматизация и внешние integrations — только после отдельного решения пользователя и оценки пользы/рисков.
- Внешний skill-адаптер возможен только как launcher/router, но не как хранилище правил агента.
