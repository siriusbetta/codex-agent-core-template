# Миграция Agent Core v2.0.0 → v2.1.0

Целевая версия Agent Core: `v2.1.0`.

DeepSeek Executor Protocol: `v1.2`.

Документ описывает переход с `v2.0.0` на `v2.1.0` и не запускает автоматическую миграцию. Он не изменяет private projects, raw sources, logs, output, архивы, Git metadata и пользовательские настройки.

## Принцип версии

Один репозиторий, одна версия Agent Core и единое каноническое ядро. Отдельные долгосрочные версии Agent Core для Windows и Linux не создаются; платформенные различия находятся в `agent/adapters/`. Отдельные platform distributions допускаются только как производные одного release commit при отдельной доказанной необходимости.

Проверки v2.1.0 статические и документационные. Платформы имеют статус `Documented; Unverified`; историческая проверка Windows → WSL ограничена конфигурацией 2026-12-14, Codex v0.174.0. `Runtime verified` не заявляется.

## A. Новая установка

1. Получить публичную версию Agent Core из согласованного целевого репозитория или ZIP-архива.
2. Поместить её в согласованный локальный каталог.
3. Открыть каталог в Codex app или совместимом AI host.
4. Начать новый чат фразой `Читай AGENTS.md. Ничего не меняй без подтверждения.`
5. Создать новый Project Layer через onboarding: `projects/_template/onboarding-questions.md` → согласованный `projects/<project_id>/project-context.md`.
6. При желании отдельно согласовать optional Execution Profile `deepseek-led` после создания Project Layer. Профиль не подключается и не активируется автоматически.

Новая установка не требует копировать старые project data или подключать Execution Profile. Существующие Project Layers без профиля являются штатным случаем.

## B. Обновление чистой Git-копии

Сценарий для Git-копии без приватных локальных изменений.

1. Проверить текущую версию и состояние рабочего дерева; зафиксировать branch/HEAD.
2. Сделать согласованный backup рабочих файлов; при Git worktree отдельно учесть расположение и доступность связанных Git metadata. Копия папки worktree не является автоматически независимым backup Git-истории.
3. После отдельного разрешения получить новую версию и просмотреть фактический diff до применения.
4. Проверить, что в копии нет private data, private projects, runtime logs и пользовательских секретов; иначе перейти к сценарию C, а не копировать поверх.
5. Применить согласованный перенос файлов; не выполнять массовое копирование поверх пользовательских данных.
6. Проверить Boot Pack, RTK policy, platform adapters, protected skills и `docs/migration-v2.0.0-to-v2.1.0.md`.
7. Проверить, что `.gitattributes` и `.png binary` не изменили неожиданно tracked content; массовую renormalization не запускать.
8. Подтвердить результат и сохранить план отката до принятия.

## C. Обновление действующего Vault

Сценарий для среды с локальными изменениями, private projects и эксплуатационными параметрами. Не заменять весь Vault безусловно и не копировать новую версию массово поверх пользовательской среды.

### C.1. До изменений

1. Проверить `git status`, branch/HEAD, untracked-файлы и staged-состояние.
2. Классифицировать локальные изменения: Agent Core, private project, raw source, logs, output, локальные инфраструктурные настройки, пользовательские настройки Advisory Worker.
3. Сделать backup рабочих файлов. Для Git repository/worktree отдельно оценить, где находятся Git metadata и доступны ли они для независимого восстановления.
4. Если требуется Git-операция или доступ к внешнему репозиторию, запросить отдельное разрешение; не выполнять принудительный откат или очистку рабочего дерева.

### C.2. Сравнение и перенос

1. Сравнить текущий Agent Core с версией v2.1.0: Boot Pack, `AGENTS.md`, `agent/`, platform adapters, protocols, docs, protected skills.
2. Составить явный список переносимых файлов и исключений; не переносить private projects, raw sources, runtime logs, output, archives и Git metadata массово.
3. Согласовать выборочный перенос только утверждённых файлов; конфликты показывать пользователю, не разрешать их молча.
4. Проверить Boot Pack после переноса: `AGENTS.md` → `RTK.md` → `boot-protocol.md` → logging/index/model/agent-vs-project/projects/index → active project context.
5. Проверить Project Layers: локальные `project-context.md`, `projects/index.md`, профили и локальные параметры не должны измениться без отдельного решения.
6. Проверить protected skills: не редактировать `.agents/skills/**` напрямую; при необходимости использовать protected-skill workflow из `agent/protocols/change-protocol.md`.
7. Проверить, что существующий Project Layer без Execution Profile продолжает работать в штатном режиме; подключать профиль не требуется.

### C.3. Что сохраняется

При обновлении действующего Vault сохранить:

- private projects и их локальные данные;
- `projects/index.md`;
- локальные project contexts;
- `agent/planning.md`;
- runtime logs;
- raw sources;
- `output/`;
- архивы;
- конфигурацию Obsidian;
- локальные инфраструктурные параметры;
- пользовательские настройки Advisory Worker.

Совместимость всех пользовательских модификаций не гарантируется без отдельной проверки. Непредусмотренные локальные изменения должны быть показаны пользователю до переноса.

### C.4. Откат

До изменения сохранить baseline затронутых файлов и план восстановления. При ошибке остановить перенос, восстановить затронутые файлы из baseline/backup и сообщить, какие изменения не были применены. Не переписывать Git-историю и не удалять пользовательские данные.

## Optional `deepseek-led`

Профиль не является обязательным и не входит в Boot Pack. Канонический протокол — `agent/protocols/deepseek-executor.md` v1.2; реестр — `agent/index.md` (`deepseek-led`, primary host DeepSeek, technical consultant Codex, activation `explicit`).

После создания проекта и отдельного согласования подключения параметры должны совпадать с канонической записью:

```yaml
execution_profile:
  id: deepseek-led
  enabled: true
  primary_host: deepseek
  technical_consultant: codex
  protocol: agent/protocols/deepseek-executor.md
  activation: explicit
```

Подключение не активирует профиль. Активация требует явного решения пользователя, согласования чтения, совместимого фактического AI host и проверки Agent Core. `Registered`, `Enabled` и `Active` — разные состояния. Existing/private projects не подключаются автоматически; для существующего проекта подключение идёт только через `agent/protocols/change-protocol.md`.

## Optional RTK

`RTK.md` входит в Boot Pack как policy-документ; его наличие не означает установку RTK. Автоматическая установка, обновление и изменение пользовательских настроек RTK запрещены без отдельного согласования. При отсутствии, несовместимости, неподдержке операции, неприемлемом преобразовании вывода или недостатке доказательств допускается согласованный native fallback. Проверки доступности и версии выполняются в platform adapters.

## Line endings и `.gitattributes`

Релиз v2.1.0 добавляет `.gitattributes`:

- `* text=auto eol=lf` — текстовые файлы нормализуются к LF;
- `*.png binary` — PNG не нормализуется как текст.

Текущие tracked-тексты уже LF; массовая renormalization не входит в миграцию. Не изменять пользовательские Git settings и не выполнять `git add --renormalize`.

## Публикация и Git-история

Нормальная публичная Git-история, предыдущие публичные версии, корректные теги и GitHub Releases допустимы. Недопустима private Git history и private data.

Не требовать переписывания root commit, замены `main` новым корневым commit, force push или удаления корректных предыдущих тегов/Releases. Публикация и теги выполняются только после отдельного согласования; clean snapshot из приватного Vault — отдельный сценарий нового/производного репозитория, а не обязательный способ обновления текущего публичного репозитория.

## Verification limitations

Проверки v2.1.0 статические; `Runtime verified` не заявляется. RTK, Codex CLI, PowerShell, WSL, `yt-dlp` и внешние AI hosts в рамках миграции не запускаются. Historical Windows → WSL проверка ограничена указанной ранее конфигурацией.

## Чек-лист миграции

- [ ] Сценарий A/B/C определён явно.
- [ ] Для C: Git status и классификация локальных изменений выполнены.
- [ ] Backup рабочих файлов и Git metadata/истории учтён.
- [ ] Выборочный перенос согласован; private data и локальные параметры сохранены.
- [ ] Protected skills не редактировались напрямую; Boot Pack и Project Layers проверены.
- [ ] Existing Project Layers без профиля работают без обязательного подключения.
- [ ] `.gitattributes`/LF проверены без массовой renormalization и переписывания истории.
- [ ] Публикационная проверка private data пройдена; Runtime verified не заявляется.
