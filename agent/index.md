# Agent Core index

Статус: рабочий индекс Agent Core.

Этот раздел является верхнеуровневой зоной Agent Core. Главный источник обязательных правил остаётся `AGENTS.md`; детальная рабочая модель и протоколы находятся внутри `agent/`.

## Назначение
`agent/` должен хранить постоянную агентскую сущность, которая загружается в начале любой рабочей сессии независимо от выбранного project layer.

К Agent Core относятся:
- модель работы агента;
- справочник host adapters для поддерживаемых AI hosts;
- platform adapters для платформенных CLI-маршрутов;
- public rationale, reference material и архитектурный контекст;
- boot-протокол и рабочие protocols;
- agent planning и work plans;
- index локальных skills.

Подробный task-based route “какую страницу читать под какую задачу” находится в [[agent/skills-index|Skills index / Task Router]]. Этот index не дублирует полный список protocol-файлов, чтобы карты не расходились.

## Текущая рабочая структура
- `start-here.md` - optional orientation pointer; не входит в обязательный Boot Pack и не заменяет `AGENTS.md` или boot-протокол.
- `model/` - модель работы агента, граница Agent Core / Project Layer, host adapters, [[agent/model/agent-capability-map|Agent capability map]].
- `protocols/` - рабочие протоколы Agent Core; выбирать конкретный protocol по задаче через [[agent/skills-index|Task Router]] или по имени файла внутри папки.
- `adapters/` - platform adapters для Windows/POSIX/WSL/macOS; не входят в Boot Pack.
- `reference-sources.md` и `model/project-brief.md` - public rationale, reference material и архитектурный контекст; не входят в обязательный Boot Pack.
- `logs/` - журналы Agent Core / infrastructure scope.
- `planning.md` - единый рабочий файл Agent Core / infrastructure planning.
- `work-plans/` - долгие планы Agent Core / infrastructure.
- `skills-index.md` - карта локальных procedural skills.

## Host adapters
- [[agent/model/host-adapters|Host adapters]] - справочник совместимости AI hosts; читать по задаче, связанной с Claude Cowork, переносимостью или host-specific правилами. Не входит в ежедневный Boot Pack Codex.

## Platform adapters
- [[agent/adapters/README|Platform adapters]] - выбор платформенного маршрута для Windows/POSIX/WSL/macOS; не входит в Boot Pack и не заменяет AI host adapters.

## Optional Execution Profiles

Канонический реестр доступных Execution Profiles. Регистрация означает только состояние Registered и не означает подключения к проекту или активации.

| ID | Protocol | Primary host | Technical consultant | Activation |
|---|---|---|---|---|
| `deepseek-led` | `agent/protocols/deepseek-executor.md` | DeepSeek | Codex | explicit |

Параметры `project-context.md` должны соответствовать этой записи. Поле `protocol` в `project-context.md` не является разрешением на чтение произвольного файла. Неизвестный ID, несовпадающий путь, роли или иные канонические параметры требуют остановки и решения пользователя. Не загружать незарегистрированные протоколы автоматически; конфигурация Execution Profile не может обходить границы Agent Core. Execution Profile определяет режим и распределение ролей, но не меняет фактический AI host.

## Active Project Layer
Project Layer выбирается отдельно. Рабочая зона проектных сущностей: `projects/`.

Доступные project layers перечислены в `projects/index.md`. Active project выбирается пользователем явно; технический `project_id` берётся из реестра и совпадает с именем папки внутри `projects/`.

- [[agent/protocols/project-layer-protocol|Project layer protocol]] - минимальный порядок создания нового project layer без жёсткого доменного шаблона.
