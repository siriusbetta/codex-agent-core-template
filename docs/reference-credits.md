# Источники и благодарности

Этот template является гибридной архитектурой. Он не является прямой копией одного репозитория.

## Основной источник вдохновения
- [karpathy gist: LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — идея compiled knowledge base между raw sources и моделью.

## Reference implementations и связанные проекты
- [NicholasSpisak/second-brain](https://github.com/NicholasSpisak/second-brain) — идеи простого second-brain / LLM Wiki workflow.
- [kytmanov/obsidian-llm-wiki-local](https://github.com/kytmanov/obsidian-llm-wiki-local) — reference для локальной LLM Wiki реализации.
- [Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) — идеи Obsidian/wiki agent, graph health, source boundaries и будущего lint.
- [coleam00/claude-memory-compiler](https://github.com/coleam00/claude-memory-compiler/tree/main) — идеи memory/compiler и durable context.
- [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) — идеи Claude + Obsidian workflow.
- [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) — reference по Obsidian-oriented skill design.
- [anthropics/skills](https://github.com/anthropics/skills) — inspiration по структуре skill-файлов и progressive disclosure.
- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) и [CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md) — reference по стилю агентских правил и task execution.
- [nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent) — дальний reference по extensibility и agent orchestration.
- [openclaw/openclaw](https://github.com/openclaw/openclaw) — дальний reference по assistant architecture и security.

## Что взято в архитектуру
- local-first Markdown knowledge base;
- разделение raw/source layer и content layer;
- approval-first изменения;
- lightweight skills;
- lint/status routines;
- scoped planning and logs;
- разделение Agent Core и Project Layers.

## Что намеренно не включено в базовый template
- автоматические setup scripts;
- обязательные MCP-зависимости;
- background daemons;
- автоматические Git operations;
- автоматический web clipping;
- local model setup;
- global/user-level skill adapter;
- private project data.
