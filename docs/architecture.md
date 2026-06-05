# Архитектура

Этот документ объясняет устройство template простым языком.

## Главная идея

Template разделяет две сущности:

- `Agent Core` — постоянные правила и процедуры агента.
- `Project Layer` — данные конкретного проекта, роли или области знаний.

Agent Core загружается всегда. Project Layer выбирается отдельно.

```text
one Agent Core -> many Project Layers
```

Так можно использовать одного агента для разных проектов, не смешивая данные между ними.

## Базовая схема

```mermaid
flowchart TD
  A[AGENTS.md] --> B[agent/protocols/boot-protocol.md]
  B --> C[agent/]
  C --> D[projects/index.md]
  D --> E[projects/<project_id>/]
  E --> F[project-context.md]
```

## Основные папки

```text
AGENTS.md
CLAUDE.md
agent/
  model/
  protocols/
  logs/
  work-plans/
  planning.md
  reference-sources.md
.agents/skills/
projects/
  _template/
raw/
output/
docs/
index.md
```

## Что за что отвечает

`AGENTS.md` — главный файл правил. С него начинается новый чат.

`CLAUDE.md` — optional host adapter. Он не заменяет `AGENTS.md`.

`agent/` — постоянная агентская часть. Здесь лежат правила, модели, протоколы, planning, work plans, logs policy и reference sources.

`.agents/skills/` — процедурные skills для Codex. Они помогают агенту выполнять типовые действия: ingest, proposal, apply, lint, planning, query и session capture.

`projects/` — project layers. В публичном template есть только `_template`. Реальный пользователь создаёт `projects/<project_id>/`.

`raw/` — исходные материалы. Их нельзя редактировать напрямую.

`agent/logs/` — active route для Agent Core / infrastructure logs. В публичном репозитории реальные logs не публикуются.

`projects/<project_id>/logs/` — project-scoped logs выбранного project layer.

`output/` — временные результаты, черновики и отчёты.

## Порядок boot

Когда пользователь пишет `читай AGENTS.md`, агент читает минимальный boot-набор:

1. `AGENTS.md`.
2. `agent/protocols/boot-protocol.md`.
3. `agent/protocols/logging-policy.md`.
4. `agent/index.md`.
5. `agent/model/agent-operating-model.md`.
6. `agent/model/agent-vs-project.md`.
7. `projects/index.md`.
8. `projects/<project_id>/project-context.md`, только если active project выбран или в реестре доступен ровно один project layer.

Если есть только `projects/_template/`, агент не выбирает его как рабочий проект. Он задаёт onboarding-вопросы и предлагает создать реальный project layer.

## Протокол изменений

Каждое изменение файлов должно проходить цикл:

```text
CAPTURE -> CLASSIFY -> PROPOSE -> APPROVE -> APPLY -> LOG -> LINT
```

Это защищает базу знаний от молчаливых изменений и помогает пользователю понимать, что именно будет изменено.

## Privacy boundary

Публичный template содержит только Agent Core и project template. Реальные project data должны жить в приватном project layer или private fork.

Нельзя публиковать без проверки:

- реальные project layers;
- raw sources;
- runtime logs;
- output drafts;
- `.archive/`;
- `.obsidian/`;
- `.DS_Store`;
- private Git history.

## Почему Obsidian

Obsidian не управляет агентом, но помогает человеку видеть структуру:

- читать Markdown-файлы;
- быстро переходить по ссылкам;
- смотреть граф связей;
- замечать пустые или изолированные разделы;
- понимать, как устроена база знаний.

Папка `.obsidian/` является локальным состоянием пользователя и не должна попадать в Git.

## Возможная будущая адаптация

Template изначально сделан под Codex app. Но сама файловая архитектура может быть адаптирована под другие инструменты, если они умеют читать локальные файлы и соблюдать правила изменения.

Дополнительные hosts подключаются через adapter files. Adapter не меняет канон Agent Core.
