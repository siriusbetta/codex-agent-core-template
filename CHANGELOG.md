# История выпусков

## v2.1.0 — готовящийся релиз

Статус: готовится к публикации; публичная дата не зафиксирована до отдельного решения о публикации.

Целевые версии: Agent Core `v2.1.0`; DeepSeek Executor Protocol `v1.2`.

### Added

- Platform Adapter Layer в `agent/adapters/` для Windows Native, Windows → WSL, Linux Native, WSL Native и macOS Native; adapters не входят в Boot Pack.
- Optional RTK policy `RTK.md`; policy входит в Boot Pack, но не требует установки RTK и не запускает его на boot.
- Optional Execution Profiles и DeepSeek Executor Protocol v1.2; `deepseek-led` зарегистрирован в `agent/index.md`, но не подключается и не активируется автоматически.
- Публичный Delegation Protocol и описание optional Advisory Worker; Worker не предполагается доступным.
- `.gitattributes` с `* text=auto eol=lf` и `*.png binary`.
- Migration guide `docs/migration-v2.0.0-to-v2.1.0.md` для трёх сценариев обновления.

### Changed

- Protected skills `youtube-transcript-ingest` и `propose-file-change` обновлены через folder-level replacement workflow; прямое редактирование protected skills остаётся запрещённым.
- Backup-документация различает обычный Git repository, Git worktree, Vault без Git, backup рабочих файлов и независимый backup Git-истории.
- YouTube protocol и skill используют platform-neutral логическую схему аргументов и согласованный временный каталог вместо обязательного POSIX `bash` и `/private/tmp`.
- Документация установки, архитектуры и публикации приведена к единому Agent Core v2.1.0 и platform-neutral правилам.

### Compatibility

- Существующие Project Layers совместимы с v2.1.0; обязательное изменение `project-context.md` не требуется.
- Project Layers без Execution Profiles продолжают работать в штатном режиме и не требуют подключения профиля.
- Подключение `deepseek-led` к новому проекту выполняется только после создания Project Layer отдельным согласованным изменением; для существующего проекта — через change protocol. Подключение не активирует профиль.
- Публичный template не подключает профили к существующим или приватным проектам; private projects, raw sources, logs, output и локальные настройки не изменяются этим выпуском.
- Не гарантируется совместимость произвольных пользовательских модификаций без отдельной проверки.

### Verification limitations

- Проверки v2.1.0 статические и документационные.
- Платформы имеют статус `Documented; Unverified`; историческая проверка Windows → WSL ограничена конфигурацией 2026-12-14, Codex v0.174.0.
- `Runtime verified` не заявляется; RTK, Codex CLI, PowerShell, WSL, `yt-dlp` и внешние AI hosts в рамках этой проверки не запускались.
- Отдельные долгосрочные версии Agent Core для Windows и Linux не создаются.

### Migration

См. `docs/migration-v2.0.0-to-v2.1.0.md`.

Релизная линия развивается нормальной Git-историей: не переписывать root commit, не делать force push и не удалять корректные публичные теги/Releases без отдельного решения. Теги и GitHub Releases создаются только после отдельного согласования.

## v2.0.0 — 2026-06-05

_Историческая запись выпуска v2.0.0; её ограничения относятся к состоянию на 2026-06-05._

Версия: `v2.0.0`.

Дата подготовки: `2026-06-05`.

Этот файл описывает текущий публичный слепок шаблона. Он не является архивом старых версий и не задаёт пользовательский маршрут к прежним выпускам.

### Что входит

- `AGENTS.md` с правилами локального агента и маршрутом явного подтверждения действий.
- `CLAUDE.md` как дополнительная входная точка для совместимых сред; основной канон остаётся в `AGENTS.md`.
- Agent Core в `agent/`: модель, протоколы, planning, политика журналов, справочные источники и work plans.
- Локальные процедурные skills в `.agents/skills/`.
- Минимальный `projects/_template/`: `README.md`, `project-context.md`, `onboarding-questions.md`.
- Протокол создания первого project layer через `agent/protocols/project-layer-protocol.md`.
- Маршрут работы с YouTube ссылками только по transcript.
- Публичная документация в `docs/`.

### Важные свойства текущего слепка

- README рассчитан на нового пользователя, который может не знать Git и GitHub.
- Реальный project layer создаётся только после ответов пользователя и отдельного подтверждения.
- Журналы в публичном шаблоне не содержат исторических записей; рабочие файлы журналов создаются при первой подтверждённой записи.
- Commit требует отдельного явного подтверждения пользователя. Согласие с планом, diff, staging или checkpoint не является разрешением на commit.
- `.gitignore` защищает private project layers, raw sources, runtime logs, output, archives, `.obsidian/`, `.DS_Store` и Clippings.

### Что не входит

- Реальные project layers.
- Raw sources.
- Заполненные runtime logs.
- Output artifacts.
- Архивы.
- История приватных проектов.
- Внутренние документы передачи между чатами или публикации.
- Метки Git, GitHub Releases или публичный архив предыдущих версий.
