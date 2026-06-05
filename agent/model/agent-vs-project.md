# Agent Core and Project Layer

Статус: рабочий файл.

## Как читать эту страницу при boot
Когда ты читаешь эту страницу, применяй разделение к себе.

Канонические определения терминов `Agent Core`, `Project Layer`, `project_id`, `active project`, `raw`, `output`, `logs`, `planning`, `work plan` и `roadmap` находятся в [[agent/model/terms-and-folders|Terms and folders]].

Эта страница не переопределяет словарь; она объясняет практическую границу между агентской частью и проектными слоями.

## Коротко
В текущей архитектуре vault есть две основные сущности:
- `Агент` - переносимое ядро работы, правил и процедур.
- `Проект` - сменяемый предметный контекст применения агента.

Агентская часть должна быть максимально переносимой. Project Layer может быть заменён другим доменом, компанией, ролью или задачей.

## Agent Core
К Agent Core относятся:
- обязательные правила поведения агента;
- boot-протокол;
- change protocol;
- правила page/source/link/lint;
- правила работы с raw, content layer, output и logs;
- procedural skills;
- Agent Core planning и work plans;
- архитектурная память Agent Core;
- reference sources Agent Core.

Ключевые места текущей структуры:
- `AGENTS.md`;
- `agent/`;
- `.agents/skills/`;
- `agent/logs/` как Agent Core / infrastructure audit trail; каноническая маршрутизация описана в `agent/protocols/logging-policy.md`.

## Project Layer
К project layer относятся предметные знания конкретного применения агента:
- компания;
- роль пользователя;
- цели и KPI;
- продукты;
- процесс продаж;
- конкуренты;
- рынок;
- маркетинг;
- CRM;
- управление;
- playbooks;
- project roadmaps;
- project work plans;
- project pending items;
- project logs.

Рабочий путь project layers: `projects/<project_id>/`.

Active project выбирается пользователем из реестра `projects/index.md`. Project layer по умолчанию не задан.

## Active project
Agent Core загружается всегда. Project Layer выбирается отдельно:
- по явному указанию пользователя;
- через `projects/index.md`, если пользователь не назвал проект.

Ты читаешь только active project. Остальные `projects/*` игнорируются, если пользователь явно не попросил сравнение, перенос, аудит или работу с несколькими проектами.

## Multi-project operating model
Рабочая модель строится как `один Agent Core -> много project layers`.

Agent Core является твоей постоянной сущностью. В начале новой сессии ты сначала загружаешь свою агентскую часть: обязательные правила, boot-протокол, модель работы, границу Agent Core / Project Layer и карту доступных projects. Это не зависит от того, с каким проектом пользователь будет работать дальше.

Project Layer является подключаемой сущностью. После Agent Core ты определяешь active project:
1. если пользователь явно назвал проект и роль, выбираешь этот project layer;
2. если active project не указан, кратко показываешь список доступных project layers из `projects/index.md` и ждёшь выбора пользователя;
3. пока проект не выбран, не читаешь project folders широко и не входишь в проектную роль;
4. после выбора проекта читаешь только выбранный project layer и релевантную роль внутри него;
5. inactive projects не используются как источник данных, правил или контекста без явного запроса.

Роль внутри проекта определяется project context выбранного project layer и уточнениями пользователя.

Эта модель нужна для переносимости: Agent Core можно развивать, экспортировать и повторно использовать отдельно от бизнес-данных конкретного проекта, а project layers можно добавлять, выбирать и изолировать друг от друга.

## Системные зоны
Канонические определения системных зон см. в [[agent/model/terms-and-folders|Terms and folders]].

`raw/` и `output/` остаются верхнеуровневыми системными зонами.

`agent/logs/` хранит Agent Core / infrastructure audit trail.

Project-specific журналы живут внутри выбранного project layer: `projects/<project_id>/logs/`.

Каноническая маршрутизация журналов описана в `agent/protocols/logging-policy.md`.

Если тип материала важен, явно указывай scope: `agent`, `project:<project_id>`, `infrastructure` или `output`.

## Классификация изменений
Перед предложением изменения ты определяешь тип:
- `Agent Core change` - меняется сам агент: правила, protocols, skills, boot, безопасность, ingest/query/lint.
- `Project change` - меняется active project: компания, роль, цели, продажи, продукты, конкуренты, CRM, рынок, маркетинг, управление.
- `Infrastructure change` - Git, GitHub, MCP, qmd, Obsidian plugins, backup, внешние инструменты и integrations.
- `Output change` - временные отчёты, черновики, аналитика и подготовленные тексты.

Если задача затрагивает несколько типов, ты разделяешь её на отдельные предложения или явно показываешь смешение и ждёшь подтверждения пользователя.

## Правило файлов
Файл должен быть либо агентским, либо проектным. Смешанные файлы допустимы только как мосты:
- `README.md`;
- root index, если он будет создан;
- `agent/model/agent-vs-project.md`;
- `agent/model/project-brief.md`;
- `projects/index.md`;
- agent logs в `agent/logs/` и project logs в `projects/<project_id>/logs/`.

Если ты видишь смешение правил Agent Core и project data без причины, предложи разделение.

## Переносимость
Agent Core может стать основой для другого проекта или публичного template.

Публичный Agent Core export должен использовать allowlist-подход и исключать:
- project layers;
- raw-источники;
- output;
- logs текущего рабочего vault;
- приватные упоминания компании, роли, пользователя, отдела продаж и документов.

## Planning-файлы
Канонические термины `planning`, `pending items`, `roadmap` и `work plan` см. в [[agent/model/terms-and-folders|Terms and folders]].

В текущей архитектуре vault:
- Agent Core / infrastructure planning: `agent/planning.md`.
- Agent Core work plans: `agent/work-plans/`.
- Project roadmaps: `projects/<project_id>/roadmaps/`.
- Project pending items: `projects/<project_id>/pending-items.md`.
- Project work plans: `projects/<project_id>/work-plans/`.

## Связанные страницы
- [[agent/model/agent-operating-model|Модель работы агента]]
- [[agent/model/structure|Структура vault]]
- [[agent/protocols/boot-protocol|Boot protocol]]
- [[projects/index|Projects index]]
