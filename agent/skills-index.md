# Индекс skills

Статус: рабочий файл.

## Назначение
Все local procedural skills живут внутри текущего проекта в `.agents/skills/`. Они являются instruction-only и не используют scripts, CLI, MCP или внешние зависимости.

Канонические определения терминов `skill`, `protected skill`, `Agent Core`, `Project Layer`, `raw`, `output` и `logs` находятся в [[agent/model/terms-and-folders|Terms and folders]].

`.agents/skills/` является отдельным technical procedural skill layer текущего vault. Agent Core хранит правила, протоколы, индексы и модели в `agent/`, но protected skill-файлы не редактируются напрямую.

## Boot-протокол нового чата
Старт нового чата не является отдельным skill. Для него используется boot-протокол из `AGENTS.md`, текущего canonical boot-набора, `agent/protocols/boot-protocol.md` и выбранного project layer. `agent/start-here.md` остаётся optional orientation pointer, но не входит в обязательный boot route.

Skills используются для процедурных действий: ingest, propose, apply, lint, planning и query. Они не заменяют обязательные правила из `AGENTS.md`.

Skills не должны дублировать подробные Agent Core правила целиком. Их задача - запускать нужную процедуру, задавать краткий порядок действий и ссылаться на канонические правила в `agent/`, если нужны детали.

## Task Router
Этот router показывает первый маршрут чтения под типовую задачу.

Он не заменяет protocols и protected skills.

Если нужны детали, читать указанный protocol и только затем соответствующий `SKILL.md`.

### TR-01 — Boot / старт нового чата
First route:
- `AGENTS.md`
- `agent/protocols/boot-protocol.md`

Protocols:
- `agent/protocols/boot-protocol.md`
- `agent/protocols/logging-policy.md`

Skill: нет отдельного skill.

Важно: boot не является skill; не читать project folders широко до выбора active project.

### TR-02 — Вопрос по Agent Core
First route:
- `agent/index.md`

Protocols:
- релевантные `agent/model/` или `agent/protocols/`

Skill:
- `query-knowledge-base`

Важно: читать минимально достаточный Agent Core контекст.

### TR-03 — Вопрос по active project
First route:
- `projects/<project_id>/project-context.md`

Protocols:
- project entry contract
- релевантные project pages

Skill:
- `query-knowledge-base`

Важно: если active project не выбран, сначала выбрать project layer через `projects/index.md`.

### TR-04 — Выбор project layer
First route:
- `projects/index.md`

Protocols:
- `agent/protocols/boot-protocol.md`

Skill:
- `query-knowledge-base`, если вопрос по базе знаний

Важно: не читать inactive projects без явного запроса.

### TR-05 — Создание нового project layer
First route:
- `projects/index.md`
- `agent/protocols/project-layer-protocol.md`

Protocols:
- `agent/protocols/project-layer-protocol.md`
- `agent/protocols/change-protocol.md`
- `agent/protocols/linking-policy.md`

Skill:
- `propose-file-change`
- `create-domain-section` только для later domain sections

Важно: создавать минимальный entry contract; доменные разделы не плодить без реальных данных.

### TR-06 — Ingest нового материала
First route:
- определить scope и источник

Protocols:
- `agent/protocols/provenance-policy.md`
- `agent/protocols/page-conventions.md`
- `agent/protocols/linking-policy.md`
- `agent/protocols/logging-policy.md`

Skill:
- `ingest-source`
- затем `propose-file-change`

Важно: raw не редактируется; перенос в content layer только после подтверждения.

### TR-07 — Изменение файлов
First route:
- классифицировать тип изменения

Protocols:
- `agent/protocols/change-protocol.md`
- `agent/protocols/logging-policy.md`
- `agent/skills-index.md`

Policy preflight перед proposal:
- Markdown content page, index, hub или source card: `agent/protocols/page-conventions.md`, `agent/protocols/provenance-policy.md`, `agent/protocols/linking-policy.md`
- Raw/source ingest: `agent/protocols/provenance-policy.md`, `agent/protocols/linking-policy.md`, `raw/README.md`
- Новая структура, папка или раздел: `agent/model/terms-and-folders.md`, `agent/protocols/linking-policy.md`; для нового project layer также `agent/protocols/project-layer-protocol.md`
- Planning, roadmap, pending, status: `agent/protocols/status-and-planning-protocol.md`
- Перенос, переименование или удаление: `agent/protocols/linking-policy.md` и link impact rules из `agent/protocols/change-protocol.md`
- Крупное или рискованное изменение: `agent/protocols/backup-and-rollback.md`
- Lint/check: `agent/protocols/lint-checklist.md`, `agent/protocols/linking-policy.md`, `agent/protocols/logging-policy.md`

Skill:
- `propose-file-change`
- после подтверждения `safe-apply-change`

Важно: не смешивать Agent Core и Project без явного подтверждения. `TR-07` не означает, что достаточно только `change-protocol` и `logging-policy`: перед предложением правки нужно догрузить policy pack по типу операции.

### TR-08 — Protected skill change
First route:
- `agent/protocols/change-protocol.md`

Protocols:
- protected skills и folder-level replacement sections

Skill:
- `propose-file-change`
- `safe-apply-change` для replacement workflow

Важно: `.agents/skills/**` не редактировать напрямую.

### TR-09 — Capture / Session Close Review
First route:
- `agent/protocols/status-and-planning-protocol.md`

Protocols:
- `agent/protocols/status-and-planning-protocol.md`
- `agent/protocols/logging-policy.md`

Skill:
- `capture-session-knowledge`

Важно: сохранять только материал с будущей рабочей ценностью.

### TR-10 — Planning / work plan / roadmap / pending
First route:
- `agent/protocols/status-and-planning-protocol.md`

Protocols:
- `agent/protocols/status-and-planning-protocol.md`

Skill:
- `update-roadmaps`

Важно: Agent planning и project planning не смешивать.

### TR-11 — Создание нового раздела
First route:
- проверить существующие index/hub pages

Protocols:
- `agent/protocols/page-conventions.md`
- `agent/protocols/linking-policy.md`
- `agent/protocols/change-protocol.md`

Skill:
- `create-domain-section`
- затем `propose-file-change`

Важно: новый project/business раздел создаётся внутри active project, не в Agent Core.

### TR-12 — Lint / self-diagnosis / link check
First route:
- определить область проверки

Protocols:
- `agent/protocols/lint-checklist.md`
- `agent/protocols/linking-policy.md`
- `agent/protocols/logging-policy.md`

Skill:
- `vault-lint`
- затем `propose-file-change` при исправлениях

Важно: lint не исправляет автоматически.

### TR-13 — Backup / rollback перед крупным изменением
First route:
- `agent/protocols/backup-and-rollback.md`

Protocols:
- `agent/protocols/backup-and-rollback.md`
- `agent/protocols/change-protocol.md`

Skill: нет отдельного skill.

Важно: Git и внешние backup-действия только после отдельного решения пользователя.

### TR-14 — Host compatibility / Claude Cowork
First route:
- `agent/model/host-adapters.md`

Protocols:
- `agent/protocols/boot-protocol.md`

Skill:
- `query-knowledge-base`, если нужен анализ Agent Core

Важно: host adapter не заменяет `AGENTS.md` и не меняет канон Agent Core.

### TR-15 — YouTube transcript / summary
First route:
- `agent/protocols/youtube-transcript-ingest-protocol.md`

Protocols:
- `agent/protocols/youtube-transcript-ingest-protocol.md`
- `agent/protocols/change-protocol.md`, если пользователь просит сохранить или интегрировать результат

Skill:
- `youtube-transcript-ingest`

Важно: YouTube URL является узким разрешением только на transcript-only получение субтитров для этой ссылки. Скачивание видео / аудио, установка зависимостей, cookies/browser profile, ASR и сохранение в vault требуют отдельного подтверждения.

### TR-16 — Delegated Worker
First route:
- `agent/protocols/delegation-protocol.md`

Protocols и справочник:
- `agent/model/host-adapters.md` — роль внешнего исполнителя и границы AI host;
- `agent/protocols/change-protocol.md`, `agent/protocols/logging-policy.md`, `agent/protocols/provenance-policy.md` — по типу задания и результата.

Skill: отдельный skill не создаётся.

Важно: Delegation Protocol — общая процедура делегирования. Advisory Worker — опциональная возможность конкретного развёртывания. DeepSeek может использоваться как Advisory Worker, только если он отдельно развёрнут, настроен и разрешён пользователем. Отсутствие Worker не блокирует Agent Core; наличие DeepSeek Executor не означает наличия Advisory Worker; Worker не запускается автоматически. Каждый запуск, задание и состав передаваемых данных согласуются отдельно; независимую приёмку выполняет текущий ответственный основной агент, участие Codex не предполагается обязательным, если он отсутствует или не определён текущим режимом.

### TR-17 — Execution Profile / deepseek-led
First route:
- `agent/index.md` — канонический реестр;
- `AGENTS.md`, раздел Execution Profiles;
- `projects/<project_id>/project-context.md` после выбора active project.

Protocols и справочник:
- `agent/protocols/boot-protocol.md` — последовательность определения и активации профиля;
- `agent/model/host-adapters.md` — совместимость host, identity и сосуществование режимов;
- `agent/protocols/deepseek-executor.md` — только после явной активации режима пользователем.

Skill: нет отдельного skill.

Важно: Registered — в реестре; Enabled — явно подключён (`enabled: true`) к выбранному Project Layer; Active — Enabled, явно выбран пользователем для текущей сессии, чтение согласовано, фактический AI host совместим, конфликтов нет. Enabled не означает Active; `enabled: false` не Enabled/Active; профиль не активируется автоматически и не меняет фактический AI host. При несовместимом host — не активировать, не имитировать и не запускать внешний host автоматически. Поле `protocol` не разрешает произвольное чтение; неизвестный ID/несовпадение параметров — остановка и вопрос пользователя. Active не переносится в новую сессию; смена проекта деактивирует предыдущий профиль; деактивация сессии не меняет `project-context.md`; постоянное отключение — отдельное согласованное изменение.

### TR-18 — Platform adapter / CLI route
First route:
- `agent/adapters/README.md`

Protocols и справочник:
- `agent/adapters/README.md` — выбор платформенного маршрута;
- `agent/model/host-adapters.md` — разграничение AI host adapter и platform adapter.
- `RTK.md` — политика RTK; проверки доступности — platform adapters.

Skill: отдельный skill не создаётся.

Важно: platform adapter не заменяет Agent Core и AI host adapter и не входит в Boot Pack. Выбор выполняется по фактической среде; при неопределённости — спросить пользователя, не угадывать и не запускать команду автоматически.

## Канонический порядок использования skills
Для текущего проекта канонической картой project-scoped skills является этот файл.

Когда задача требует процедурного действия - ingest, propose, apply, create-domain-section, lint, session capture, planning или query - ты:

1. Находишь подходящий skill в этом индексе.
2. Read-only читаешь соответствующий `.agents/skills/<name>/SKILL.md`, если это разрешено правилами текущей сессии и нужно для процедуры.
3. Следуешь процедуре skill только в рамках `AGENTS.md` и Agent Core протоколов текущего проекта.
4. Не используешь external/global/user-level skills как правила текущего проекта.
5. Не редактируешь protected skill-файлы напрямую.

## Runtime discovery gap
Иногда текущий AI host может не показать локальный skill как активный runtime skill, хотя он перечислен в этом индексе и существует на диске в `.agents/skills/<name>/SKILL.md`.

В таком случае:
- кратко сообщи пользователю, что skill не активен как runtime skill текущей сессии, но существует как локальный protected instruction file текущего vault;
- если задача и разрешения позволяют, read-only прочитай локальный `SKILL.md` по точному пути из этого index и используй его как procedural guidance внутри текущих Agent Core protocols;
- если файл отсутствует на диске, сообщи о расхождении и используй ближайший канонический protocol из `agent/protocols/`;
- не используй внешний/global skill с похожим названием как замену локального skill;
- это правило не разрешает редактировать `.agents/skills/**` напрямую и не расширяет права на широкий поиск, scripts, MCP, GUI, интернет или внешние папки.

## Операционные стандарты
Перед изменением content pages или project layer ты учитываешь:
- [[agent/protocols/page-conventions|Правила страниц базы знаний]] - как оформлять content pages;
- [[agent/protocols/provenance-policy|Правила источников]] - как показывать источники знаний;
- [[agent/protocols/linking-policy|Правила связей]] - как создавать и поддерживать связи между страницами;
- [[agent/protocols/lint-checklist|Чеклист проверки vault]] - как проверять порядок в vault;
- [[agent/protocols/status-and-planning-protocol|Протокол статуса и планирования]] - как маршрутизировать заметки, собирать статус, вести work plans и закрывать сессию.

## Типы skills
Текущие skills являются core procedural skills: они описывают, как ты безопасно работаешь с файлами, источниками, content pages, planning и lint.

В будущем могут появиться project/domain skills под конкретный проектный контекст: процессы, CRM, продукты, конкуренты, маркетинг, операции или управление. Такие skills не должны смешиваться с core procedural skills и должны создаваться только после отдельного согласования.

## ingest-source
- Путь: `.agents/skills/ingest-source/SKILL.md`
- Когда используется: при добавлении нового материала.
- Что делает: классифицирует материал, предлагает место хранения, готовит ingest-план.
- Чего не делает: не изменяет файлы без подтверждения и не переписывает raw.

## propose-file-change
- Путь: `.agents/skills/propose-file-change/SKILL.md`
- Когда используется: перед любым изменением файлов.
- Что делает: формирует предложение изменения с файлами, рисками и запросом подтверждения.
- Чего не делает: не применяет изменения.

## safe-apply-change
- Путь: `.agents/skills/safe-apply-change/SKILL.md`
- Когда используется: после подтверждения пользователя.
- Что делает: применяет только согласованные изменения и обновляет журналы.
- Чего не делает: не расширяет задачу по собственной инициативе.

## create-domain-section
- Путь: `.agents/skills/create-domain-section/SKILL.md`
- Когда используется: при появлении нового домена знаний.
- Что делает: предлагает структуру раздела и связи.
- Чего не делает: не создаёт разделы без подтверждения.

## vault-lint
- Путь: `.agents/skills/vault-lint/SKILL.md`
- Когда используется: для проверки порядка в vault.
- Что делает: ищет проблемы ссылок, orphan pages, неактуальные страницы, дубли, pending items, необработанные raw-источники, Web Clipper inbox и страницы без источников.
- Чего не делает: не исправляет проблемы без подтверждения.

## capture-session-knowledge
- Путь: `.agents/skills/capture-session-knowledge/SKILL.md`
- Когда используется: когда в чате появилась важная информация, идея, план, задача, договорённость или пользователь завершает сессию.
- Что делает: предлагает, что сохранить и куда; запускает Session Close Review при переносе контекста в новый чат.
- Чего не делает: не сохраняет всё подряд и не пишет без подтверждения.

## update-roadmaps
- Путь: `.agents/skills/update-roadmaps/SKILL.md`
- Когда используется: для ведения Agent planning, project roadmaps / pending items и долгих work plans.
- Что делает: предлагает обновления planning, roadmap, pending или work plan-файлов. Agent Core / infrastructure planning живёт в `agent/planning.md`, project roadmaps живут в `projects/<project_id>/roadmaps/`, work plans живут в `agent/work-plans/` и `projects/<project_id>/work-plans/`.
- Чего не делает: не включает Git, GitHub, MCP или интеграции без отдельного решения пользователя.

## query-knowledge-base
- Путь: `.agents/skills/query-knowledge-base/SKILL.md`
- Когда используется: при вопросах по базе знаний.
- Что делает: отвечает по Agent Core, active project layer и при необходимости raw.
- Чего не делает: не выдумывает данные и не использует архивные или соседние проекты.

## youtube-transcript-ingest
- Путь: `.agents/skills/youtube-transcript-ingest/SKILL.md`
- Когда используется: когда пользователь прислал YouTube URL и попросил конспект, расшифровку, тезисы, таймкоды или анализ; если YouTube URL прислан без комментариев, агент делает подробное структурное резюме по transcript-only маршруту.
- Что делает: получает subtitles / auto-subtitles без скачивания видео или аудио, чистит transcript, даёт резюме и предлагает аргументированный вариант хранения или интеграции.
- Чего не делает: не устанавливает зависимости, не использует cookies/browser profile, не запускает ASR, не сохраняет в vault и не меняет файлы без отдельного подтверждения.
