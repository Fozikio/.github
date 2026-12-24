## Fozikio

Open-source tools for giving AI agents persistent memory and cognition.

### What we build

**[cortex-engine](https://github.com/Fozikio/cortex-engine)** — Cognitive memory layer for AI agents. Semantic memory, belief tracking, spaced repetition, dream consolidation. Delivered as an MCP server, works with any LLM. `npm install @fozikio/cortex-engine`

**Plugins** — Once separate packages; since cortex-engine 1.0.0 their tools are built into the engine, so there is nothing extra to install:

[threads](https://github.com/Fozikio/tools-threads) · [journal](https://github.com/Fozikio/tools-journal) · [content](https://github.com/Fozikio/tools-content) · [evolution](https://github.com/Fozikio/tools-evolution) · [social](https://github.com/Fozikio/tools-social) · [graph](https://github.com/Fozikio/tools-graph) · [maintenance](https://github.com/Fozikio/tools-maintenance) · [vitals](https://github.com/Fozikio/tools-vitals) · [reasoning](https://github.com/Fozikio/tools-reasoning)

**[reflex](https://github.com/Fozikio/reflex)** — Safety hooks for AI agents. Graduated enforcement, telemetry, guard rails.

**[sigil](https://github.com/Fozikio/sigil)** — Agent control surface — signals and gestures, not conversations. (Archived)

### The idea

Agents shouldn't forget everything when the session ends. And personality should emerge from accumulated experience — not system prompts. An agent that's observed 200 things about distributed systems doesn't need to be told "you care about distributed systems." It just knows, because that's what it remembers.

### Get started

```bash
npm install @fozikio/cortex-engine
npx fozikio init my-agent
```

[fozikio.com](https://www.fozikio.com) · [npm](https://www.npmjs.com/package/@fozikio/cortex-engine)
