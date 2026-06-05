# Project Context

Статус: template.

Этот файл является примером минимальной входной точки project layer. Пока он лежит в `projects/_template/`, он не является context реального active project.

## Project id
`<project_id>`

## Project name
`<project name>`

## Agent role
`<agent role>`

## Purpose
Опишите, зачем нужен этот project layer и какую работу агент должен поддерживать.

## Scope
Входит в scope:
- ...

Не входит в scope:
- ...

## Knowledge boundaries
- Агент не должен выдумывать project facts.
- Project knowledge добавляется только из сообщений пользователя, локальных источников или явно согласованных внешних источников.
- Если данных нет, агент говорит об этом прямо и предлагает, что уточнить.

## Trusted sources
- ...

## When to read what
- Для старта project task: этот `project-context.md`.
- Для структуры проекта: `README.md`.
- Остальные страницы читать только после их создания и по необходимости задачи.

## Related
- [[projects/_template/README|Project template README]]
- [[projects/_template/onboarding-questions|Onboarding questions]]
