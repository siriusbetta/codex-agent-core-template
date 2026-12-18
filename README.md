# Codex Agent Core Template

Версия: `v2.1.0`.

Шаблон локального агента для Codex app и опциональных совместимых AI hosts.

Происхождение шаблона: `TheMuleA/codex-agent-core-template`; целевой публичный репозиторий установки этой версии: `siriusbetta/codex-agent-core-template`. Указание URL не заявляет GitHub fork relationship без отдельного подтверждения.

Он помогает создать AI-агента, который работает не только в чате, а с обычной папкой Markdown-файлов на вашем компьютере. Эти файлы можно читать руками, открывать в Obsidian, смотреть в графе связей и переносить между инструментами.

Agent Core — local-first: правила, протоколы и знания хранятся в обычных файлах на вашем компьютере, а AI host является интерфейсом, который читает эти файлы и следует approval-first.

Основной ожидаемый AI host в штатном режиме — Codex app. Дополнительные hosts и optional Execution Profiles подключаются явно и не заменяют Agent Core.

Главная идея:

```text
Один Agent Core -> много Project Layers
```

`Agent Core` — это “как агент работает”: правила безопасности, boot, согласование изменений, работа с источниками, links, planning, logs, lint и skills.

`Project Layer` — это “с чем агент работает”: конкретный проект, роль, исследование, личная база знаний или другой контекст пользователя.

## Кому подходит

Template может быть полезен, если вы хотите:

- вести локальную базу знаний вместе с AI-агентом;
- хранить знания в понятных Markdown-файлах;
- не терять решения, планы и договорённости между чатами;
- разделять разные проекты и роли;
- использовать Obsidian для просмотра структуры;
- держать приватные project data отдельно от переносимого Agent Core.

Git и GitHub знать не обязательно. Достаточно уметь создать папку, открыть её в Codex app и подтверждать изменения, которые агент предлагает перед записью.

## Что внутри

- `AGENTS.md` — главные правила поведения агента.
- `RTK.md` — optional policy использования RTK; входит в Boot Pack, но не требует установки.
- `CLAUDE.md` — optional adapter для Claude-compatible среды; не заменяет `AGENTS.md`.
- `agent/` — Agent Core: модель, протоколы, planning, политика журналов, справочные источники и work plans.
- `agent/adapters/` — platform adapters для Windows, POSIX, WSL и macOS; не входят в Boot Pack.
- `agent/protocols/deepseek-executor.md` — optional Execution Profile protocol v1.2; не активируется автоматически.
- `.agents/skills/` — локальные procedural skills для Codex; protected skill-файлы не редактируются агентом напрямую.
- `projects/_template/` — минимальный шаблон первого project layer.
- `raw/` — место для исходных материалов, которые нельзя редактировать напрямую.
- `output/` — временные результаты и черновики.
- `docs/` — публичная документация, включая platform routes, migration и publication checklist.
- `.gitattributes` — LF-политика для текстовых файлов и binary policy для PNG.

Реальные project layers, raw sources, runtime logs, output artifacts, archives, `.obsidian/` и `.DS_Store` не должны попадать в публичный Git.

## Поддерживаемые платформы

| Платформа | Platform adapter | Статус |
|---|---|---|
| Windows Native | `agent/adapters/windows/native.md` | Documented; Unverified |
| Windows → WSL | `agent/adapters/windows/wsl-bridge.md` | Documented; Historical verified только для 2026-12-14, Codex v0.174.0; текущий шаблон Unverified |
| Linux Native | `agent/adapters/posix/native.md` | Documented; Unverified |
| WSL Native | `agent/adapters/posix/native.md` | Documented; Unverified |
| macOS Native | `agent/adapters/posix/native.md` | Documented; Unverified |

Один Agent Core, один репозиторий и одна версия. Различия платформ находятся в platform adapters; отдельные долгосрочные версии Agent Core для Windows и Linux не ведутся. Отдельные platform distributions допускаются только как производные одного release commit при отдельной доказанной необходимости. Наличие документации не означает статус `Runtime verified`.

Проверки v2.1.0 статические и документационные; фактические runtime-проверки платформ не заявлялись. Историческая Windows → WSL проверка ограничена конфигурацией 2026-12-14, Codex v0.174.0.

## Optional Execution Profiles

Штатный режим действует без профиля. Optional `deepseek-led` зарегистрирован в `agent/index.md`, его протокол — `agent/protocols/deepseek-executor.md` v1.2. Регистрация не означает подключения или активации. Профиль подключается только после создания project layer отдельным согласованным изменением `project-context.md`; активация требует явного решения пользователя, совместимого фактического AI host и проверки Agent Core. Execution Profile не меняет фактический AI host. Наличие протокола или профиля не означает доступность DeepSeek, Codex или другого AI host. Подробности — `docs/installation.md` и `agent/protocols/project-layer-protocol.md`.

## Optional RTK

RTK не является обязательным условием Agent Core. `RTK.md` входит в Boot Pack как policy-документ; Boot его загружает, но не запускает RTK, не проверяет версию или сеть и не устанавливает зависимости. RTK не устанавливается и не обновляется автоматически; при отсутствии, несовместимости или неприемлемом преобразовании вывода допускается согласованный native fallback. Проверки доступности и версии выполняются в platform adapters.

## Быстрый старт через Codex

Если у вас уже установлен Codex app:

1. Создайте на компьютере пустую папку для будущего агента.
2. Откройте эту папку в Codex app как рабочую папку проекта.
3. Напишите Codex в чате:

```text
Скачай и разверни в эту папку шаблон локального агента из репозитория:
https://github.com/siriusbetta/codex-agent-core-template

Ничего не публикуй на GitHub.
Если нужен доступ к интернету, терминалу или изменение файлов, сначала объясни действие и спроси подтверждение.
После загрузки прочитай AGENTS.md. Ничего не меняй без подтверждения.
```

4. Codex предложит способ загрузки: через Git, если он доступен, или через ZIP-архив.
5. После загрузки начните новый чат в Codex фразой:

```text
Читай AGENTS.md. Ничего не меняй без подтверждения.
```

6. Если реальный project layer ещё не создан, агент задаст вопросы для первого проекта.
7. После ваших ответов агент предложит создать `projects/<project_id>/`.
8. Файлы будут созданы или изменены только после вашего подтверждения.

## Если Codex не может скачать репозиторий

1. Откройте страницу репозитория на GitHub.
2. Нажмите `Code` -> `Download ZIP`.
3. Распакуйте архив в отдельную папку.
4. Откройте эту папку в Codex app.
5. Начните новый чат:

```text
Читай AGENTS.md. Ничего не меняй без подтверждения.
```

## Первый project layer

`projects/_template/` — это не готовый рабочий проект, а минимальный пример структуры.

При первом запуске агент использует `projects/_template/onboarding-questions.md`, чтобы собрать базовые ответы:

- технический `project_id`;
- человекочитаемое название проекта;
- роль агента;
- цель project layer;
- границы scope;
- доверенные источники;
- первые нужные разделы, если они уже понятны.

После ответов агент должен предложить минимальный каркас:

```text
projects/<project_id>/
  README.md
  project-context.md
```

Дополнительные страницы и папки создаются позже только при реальной потребности: pending items, roadmaps, work plans, logs, role pages, domains или source maps.

## Как агент меняет файлы

Агент не должен молча переписывать вашу базу знаний. Любое изменение проходит цикл:

```text
CAPTURE -> CLASSIFY -> PROPOSE -> APPROVE -> APPLY -> LOG -> LINT
```

По смыслу:

1. агент понял, что нужно сохранить или изменить;
2. определил тип изменения;
3. предложил конкретные файлы и текст;
4. дождался вашего подтверждения;
5. применил изменение;
6. записал, что было сделано;
7. проверил, что структура не сломалась.

Терминал, Git, GitHub, внешние сервисы, MCP, scripts и GUI-приложения используются только после отдельного подтверждения.

## Obsidian

Obsidian не обязателен, но полезен для чтения Markdown-файлов и просмотра графа связей.

![Граф связей Agent Core в Obsidian](docs/assets/obsidian-graph.png)

Папка `.obsidian/` является локальным состоянием пользователя и не должна попадать в Git.

## Что входит в текущую версию v2.1.0

- Platform Adapter Layer для Windows Native, Windows → WSL, Linux Native, WSL Native и macOS Native; adapters не входят в Boot Pack.
- Optional RTK policy `RTK.md`; Boot Pack содержит policy-документ, но не требует установки RTK.
- Optional Execution Profiles и DeepSeek Executor Protocol v1.2; `deepseek-led` зарегистрирован, но не подключается и не активируется автоматически.
- Публичный Delegation Protocol и optional Advisory Worker; Worker не предполагается доступным и не запускается автоматически.
- Cross-platform документация: нейтральные backup-формулировки, различие Git repository / Git worktree backup, YouTube logical argument schema без универсального POSIX-пути или синтаксиса.
- Обновления protected skills для YouTube и `propose-file-change`; прямое редактирование protected skills остаётся запрещённым.
- `.gitattributes` с LF-политикой и binary-правилом для PNG.
- Совместимость существующих Project Layers и migration guide v2.0.0 → v2.1.0.

Описание текущего выпуска: `CHANGELOG.md`.

Руководство миграции: `docs/migration-v2.0.0-to-v2.1.0.md`.

## Безопасность и приватность

`.gitignore` по умолчанию защищает зоны, которые часто содержат приватные данные:

- project layers, кроме `projects/_template/`;
- raw sources;
- runtime logs;
- output;
- local archives;
- `.obsidian/`;
- `.DS_Store`;
- Clippings / Web Clipper inbox.

Перед публикацией своего fork проверьте `docs/publication-checklist.md`.

## Лицензия

Проект распространяется под лицензией MIT. См. `LICENSE`.
