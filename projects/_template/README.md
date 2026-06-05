# Project Layer Template

Статус: template.

Эта папка показывает минимальный стартовый набор для первого project layer.

`projects/_template/` не является рабочим проектом. Агент не должен выбирать его как active project.

## Минимальный состав нового project layer

```text
projects/<project_id>/
  README.md
  project-context.md
```

Дополнительные страницы и папки создаются позже только при конкретной потребности пользователя.

## Первый запуск

Если реального project layer ещё нет, агент задаёт вопросы из [[projects/_template/onboarding-questions|onboarding questions]] и затем предлагает создать `projects/<project_id>/` по `agent/protocols/project-layer-protocol.md`.
