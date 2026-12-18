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
RTK.md
.gitattributes
CLAUDE.md
agent/
  adapters/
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

`RTK.md` — документ политики использования RTK; входит в Boot Pack как policy, но не означает установку RTK. Boot загружает документ политики и не запускает RTK, не проверяет версию, не инициирует терминальные команды, не проверяет сеть и не устанавливает зависимости.

`.gitattributes` — политика окончаний строк для репозитория: текстовые файлы нормализуются к LF, PNG остаётся binary. Она обеспечивает воспроизводимость checkout под Windows и POSIX и не меняет правила Agent Core.

`CLAUDE.md` — optional host adapter. Он не заменяет `AGENTS.md`.

`agent/` — постоянная агентская часть. Здесь лежат правила, модели, протоколы, planning, work plans, logs policy и reference sources.

`agent/adapters/` — platform adapters для Windows/POSIX/WSL/macOS команд, путей и проверок. Они дополняют Agent Core и AI host adapters, не заменяют их, не входят в Boot Pack и выбираются по фактической среде выполнения.

`.agents/skills/` — процедурные skills для Codex. Они помогают агенту выполнять типовые действия: ingest, proposal, apply, lint, planning, query и session capture.

`projects/` — project layers. В публичном template есть только `_template`. Реальный пользователь создаёт `projects/<project_id>/`.

`raw/` — исходные материалы. Их нельзя редактировать напрямую.

`agent/logs/` — active route для Agent Core / infrastructure logs. В публичном репозитории реальные logs не публикуются.

`projects/<project_id>/logs/` — project-scoped logs выбранного project layer.

`output/` — временные результаты, черновики и отчёты.

## Execution Profiles (optional)

Штатный режим действует без профиля. Execution Profile — optional протокол режима исполнения; он не входит в Boot Pack и не заменяет Agent Core. Канонический реестр — `agent/index.md`; зарегистрированный `deepseek-led` использует `agent/protocols/deepseek-executor.md` v1.2.

Профиль проходит состояния `Registered` → `Enabled` → `Active` только в пределах выбранного Project Layer: регистрация не подключает профиль, подключение не активирует его, `enabled: false` не является Enabled/Active. Для подключения нужен Project Layer и отдельное согласованное изменение проектной конфигурации; существующие/приватные проекты не подключаются автоматически. Активация требует явного решения пользователя, согласованного чтения канонического протокола, совместимого фактического AI host и полной проверки Agent Core. Execution Profile не меняет фактический AI host; при конфликте или несовместимости профиль не активируется. Деактивация текущей сессии не изменяет `project-context.md`.

## Порядок boot

Когда пользователь пишет `читай AGENTS.md`, агент читает минимальный boot-набор:

1. `AGENTS.md`.
2. `RTK.md`.
3. `agent/protocols/boot-protocol.md`.
4. `agent/protocols/logging-policy.md`.
5. `agent/index.md`.
6. `agent/model/agent-operating-model.md`.
7. `agent/model/agent-vs-project.md`.
8. `projects/index.md`.
9. `projects/<project_id>/project-context.md`, только если active project выбран или в реестре доступен ровно один project layer.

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

## AI hosts и переносимость

Основной ожидаемый AI host в штатном режиме — Codex app. Сама файловая архитектура может быть адаптирована под другие инструменты, если они умеют читать локальные файлы и соблюдать правила изменения.

Дополнительные AI hosts подключаются через host adapter files. Платформенные маршруты команд находятся в platform adapters; отдельные долгосрочные версии Agent Core для платформ не ведутся. Optional Execution Profiles не меняют фактический AI host и не запускают внешний host автоматически. Ни один из типов адаптеров или профилей не меняет канон Agent Core.
