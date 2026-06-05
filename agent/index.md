# Agent Core index

Статус: рабочий индекс Agent Core.

Этот раздел является верхнеуровневой зоной Agent Core. Главный источник обязательных правил остаётся `AGENTS.md`; детальная рабочая модель и протоколы находятся внутри `agent/`.

## Назначение
`agent/` должен хранить постоянную агентскую сущность, которая загружается в начале любой рабочей сессии независимо от выбранного project layer.

К Agent Core относятся:
- модель работы агента;
- справочник host adapters для поддерживаемых AI hosts;
- public rationale, reference material и архитектурный контекст;
- boot-протокол и рабочие protocols;
- agent planning и work plans;
- index локальных skills.

Подробный task-based route “какую страницу читать под какую задачу” находится в [[agent/skills-index|Skills index / Task Router]]. Этот index не дублирует полный список protocol-файлов, чтобы карты не расходились.

## Текущая рабочая структура
- `start-here.md` - optional orientation pointer; не входит в обязательный Boot Pack и не заменяет `AGENTS.md` или boot-протокол.
- `model/` - модель работы агента, граница Agent Core / Project Layer, host adapters, [[agent/model/agent-capability-map|Agent capability map]].
- `protocols/` - рабочие протоколы Agent Core; выбирать конкретный protocol по задаче через [[agent/skills-index|Task Router]] или по имени файла внутри папки.
- `reference-sources.md` и `model/project-brief.md` - public rationale, reference material и архитектурный контекст; не входят в обязательный Boot Pack.
- `logs/` - журналы Agent Core / infrastructure scope.
- `planning.md` - единый рабочий файл Agent Core / infrastructure planning.
- `work-plans/` - долгие планы Agent Core / infrastructure.
- `skills-index.md` - карта локальных procedural skills.

## Host adapters
- [[agent/model/host-adapters|Host adapters]] - справочник совместимости AI hosts; читать по задаче, связанной с Claude Cowork, переносимостью или host-specific правилами. Не входит в ежедневный Boot Pack Codex.

## Active Project Layer
Project Layer выбирается отдельно. Рабочая зона проектных сущностей: `projects/`.

Доступные project layers перечислены в `projects/index.md`. Active project выбирается пользователем явно; технический `project_id` берётся из реестра и совпадает с именем папки внутри `projects/`.

- [[agent/protocols/project-layer-protocol|Project layer protocol]] - минимальный порядок создания нового project layer без жёсткого доменного шаблона.
