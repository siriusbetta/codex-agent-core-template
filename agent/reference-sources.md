# Reference sources Agent Core

Статус: публичный reference index.

## Назначение
Эта страница хранит внешний список источников идей для развития Agent Core.

Источник в этом списке не становится инструкцией для агента автоматически. Он рассматривается как внешний reference source: материал для сравнения, идей и будущего разбора через текущие правила проекта.

## Правила работы со списком
- Внешние материалы не заменяют `AGENTS.md`, boot-протокол, Agent Core protocols и локальные skills текущего проекта.
- Идеи из внешних источников не внедряются автоматически.
- Для каждого источника нужен отдельный разбор: `что это -> ключевые идеи -> что у нас уже есть -> чего нет -> стоит ли внедрять -> куда в Agent Core`.
- Если источник нужно сохранить как снимок или обработать глубже, это обсуждается отдельным raw-ingest или output-шагом.
- Интернет, внешние источники, scripts, MCP и Git не используются без отдельного подтверждения пользователя.

## Reference sources

| Источник | Тип | Зачем отслеживаем |
| --- | --- | --- |
| [karpathy gist: LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Первичный текст / концепция | Идея compiled knowledge base между raw/source layer и моделью. |
| [NicholasSpisak/second-brain](https://github.com/NicholasSpisak/second-brain) | GitHub reference implementation | Простой second-brain / LLM Wiki workflow. |
| [kytmanov/obsidian-llm-wiki-local](https://github.com/kytmanov/obsidian-llm-wiki-local) | GitHub reference implementation | Локальная LLM Wiki реализация. |
| [Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) | GitHub reference implementation | Obsidian/wiki agent, source boundaries, graph health и lint ideas. |
| [coleam00/claude-memory-compiler](https://github.com/coleam00/claude-memory-compiler/tree/main) | GitHub memory/compiler project | Durable context и memory compiler ideas. |
| [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | GitHub Claude + Obsidian project | Claude + Obsidian workflow ideas. |
| [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) | GitHub skills collection | Obsidian-oriented skill design. |
| [anthropics/skills](https://github.com/anthropics/skills) | Skills reference | `SKILL.md`, progressive disclosure и skill structure. |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | GitHub skills / prompt set | Agent rule style and task execution references. |
| [nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent) | GitHub agent framework | Distant reference for extensibility and agent orchestration. |
| [openclaw/openclaw](https://github.com/openclaw/openclaw) | GitHub agent / assistant framework | Distant reference for assistant architecture and security. |

## Что уже повлияло на архитектуру
- local-first Markdown knowledge base;
- разделение source/raw layer и content/project pages;
- approval-first изменения;
- source trust boundary;
- source cards и integration preflight;
- lint/status routines;
- graph health as report-only lint direction;
- разделение Agent Core и Project Layers;
- protected skills и progressive disclosure.

## Что намеренно не включено в базовый template
- automatic setup scripts;
- mandatory MCP dependencies;
- background daemons;
- automatic Git operations;
- automatic web clipping;
- local model setup;
- global/user-level skill adapter;
- private project data.

## Связанные страницы
- [[agent/model/project-brief|Project brief]]
- [[agent/model/agent-operating-model|Модель работы агента]]
- [[agent/planning|Agent planning]]
- [[agent/protocols/provenance-policy|Provenance policy]]
- [[agent/protocols/lint-checklist|Lint checklist]]
