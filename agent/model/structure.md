# Vault structure

Статус: рабочий файл.

## Корень проекта
Корень проекта является единственным рабочим пространством агента. Вложенную папку с тем же названием создавать нельзя.

## Стартовые и справочные файлы
- `AGENTS.md` - главный источник обязательных инвариантов поведения агента.
- `RTK.md` - политика использования RTK; входит в Boot Pack; наличие файла не требует установки инструмента.
- `README.md` - справка для пользователя о назначении проекта и порядке работы.
- `index.md` - главный навигационный index vault.
- `agent/index.md` - рабочий index Agent Core.
- `projects/index.md` - рабочий index project layers.

## Основные слои
- `Agent Core` - постоянное переносимое ядро: правила, protocols, skills, boot, безопасность, ingest/query/lint, page/source/link rules.
- `Project Layer` - выбираемый предметный контекст применения агента.
- `System zones` - `raw/` и `output/`; active Agent Core logs живут в `agent/logs/`, project-specific журналы - внутри соответствующего project layer. Каноническая маршрутизация журналов описана в `agent/protocols/logging-policy.md`.

## `agent/`
Рабочая зона Agent Core.

Текущая рабочая структура:
- `agent/index.md` - входная карта Agent Core.
- `agent/model/` - модель работы, граница Agent/Project, структура, термины, capability map.
- `agent/protocols/` - рабочие протоколы Agent Core; конкретный protocol выбирается по задаче через [[agent/skills-index|Task Router]] или по имени файла внутри папки.
- `agent/adapters/` - platform adapters для Windows/POSIX/WSL/macOS; не входят в Boot Pack.
- `agent/reference-sources.md` и `agent/model/project-brief.md` - public rationale, reference material и архитектурный контекст; не входят в обязательный Boot Pack.
- `agent/logs/` - журналы Agent Core / infrastructure scope.
- `agent/planning.md` - единый рабочий файл Agent Core / infrastructure planning.
- `agent/work-plans/` - долгие Agent Core / infrastructure work plans.
- `agent/skills-index.md` - index procedural skills.

## `projects/`
Рабочая зона project layers.

Текущая рабочая структура:
- `projects/index.md` - реестр project layers и правило выбора active project.
- `projects/<project_id>/project-context.md` - входная точка project layer.
- `projects/<project_id>/logs/` - журналы project scope, включая project/source ingest.
- `projects/<project_id>/roadmaps/` - project roadmaps.
- `projects/<project_id>/work-plans/` - project/business work plans.
- `projects/<project_id>/pending-items.md` - открытые project/business вопросы.
- профильные доменные папки project layer.

Текущие project layers перечислены в `projects/index.md`. Active project выбирается пользователем при старте рабочей задачи.

## `.agents/skills/`
Project-scoped procedural skills остаются на верхнем уровне. В Codex app они доступны как локальные skills текущего проекта; в других hosts читаются через host adapter как обычные protected instruction files. В текущем рабочем режиме они instruction-only: без scripts, CLI, MCP и внешних зависимостей.

Skills считаются protected procedural layer текущего vault. Их нельзя редактировать напрямую, если они защищены текущим change protocol; для них используется ручной replacement-процесс.

## `raw/`
Зона исходников. Материалы сохраняются в исходном или максимально близком к исходному виде.

Существующие raw-файлы нельзя редактировать, улучшать, сокращать, переписывать или удалять без отдельного подтверждения.

В `raw/` хранятся source assets: изображения, сканы, вложения, схемы, таблицы, PDF, DOCX, XLSX, видео-транскрипты и другие исходные файлы.

## `output/`
Зона временных результатов: черновики, отчёты, рабочие тексты, аналитика и подготовленные документы.

Содержимое `output/` не становится рабочим источником истины автоматически.

## `agent/logs/`
Активные журналы Agent Core / infrastructure scope:
- `change-log.md`;
- `decision-log.md`;
- `lint-log.md`.

В публичном шаблоне эти файлы могут отсутствовать. Они создаются при первой подтверждённой записи; до этого в `agent/logs/` достаточно `README.md` и `.gitkeep`.

Project/source ingest фиксируется в `projects/<project_id>/logs/ingest-log.md`.

Полная политика маршрутизации и текущая scoped-структура logs описаны в `agent/protocols/logging-policy.md`.

## `.archive/`
Локальная архивная зона неактивных материалов.

`.archive/` не является active layer, не читается на boot и не используется как источник текущих правил или проектных данных без отдельного явного запроса пользователя.
