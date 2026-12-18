# Projects Index

Статус: публичный template registry.

`projects/` хранит project layers. Agent Core загружается первым; project layer выбирается отдельно.

## Публичный шаблон

- `projects/_template/` — минимальный пример стартовых файлов.
- `projects/_template/onboarding-questions.md` — вопросы для создания первого real project layer.

`_template` не является active project и не должен использоваться как рабочий контекст.

## Как создать первый project layer

Создание нового project layer выполняется по `agent/protocols/project-layer-protocol.md`.

Минимальный каркас:

```text
projects/<project_id>/
  README.md
  project-context.md
```

Агент должен:
1. задать вопросы из `projects/_template/onboarding-questions.md`;
2. предложить `project_id`, display name, роль, назначение и границы знаний;
3. добавить строку в этот файл;
4. создать `projects/<project_id>/project-context.md`;
5. создать `projects/<project_id>/README.md`;
6. выполнить запись только после подтверждения пользователя.

Дополнительные папки и страницы создаются позже только при конкретной потребности пользователя.

## Правило выбора active project

В начале рабочей сессии агент:

1. загружает Agent Core;
2. читает этот registry как список доступных project layers;
3. определяет active project по явному указанию пользователя или, если в реестре доступен ровно один project layer, использует его;
4. спрашивает пользователя, если проектов несколько и active project не указан;
5. читает только выбранный project layer и релевантные страницы;
6. игнорирует остальные project layers, если пользователь явно не попросил comparison, migration, audit или multi-project work.

## Available private project layers

В публичном template нет private project layers.

Если этот раздел пустой и существует только `projects/_template/`, агент должен:
1. не выбирать `_template` как active project;
2. сообщить, что project layer ещё не создан;
3. задать вопросы из `projects/_template/onboarding-questions.md`;
4. предложить создать `projects/<project_id>/` только после подтверждения пользователя.
