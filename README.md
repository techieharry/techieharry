<h1 align="center">Haris Yusuf</h1>

<p align="center">
  <b>Building infrastructure for AI coding agents.</b><br>
  <sub>Toronto, ON · Open to roles in AI developer tooling, agent infrastructure, and LLM evaluation</sub>
</p>

<p align="center">
  <a href="https://github.com/techieharry/ToolMaster">
    <img src="https://img.shields.io/badge/current_focus-ToolMaster-blue?style=flat-square" alt="current focus: ToolMaster">
  </a>
  <img src="https://img.shields.io/badge/language-Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/location-Toronto-red?style=flat-square" alt="Toronto">
  <img src="https://img.shields.io/badge/status-open_to_work-brightgreen?style=flat-square" alt="open to work">
</p>

---

## 🛠 Current focus: [ToolMaster](https://github.com/techieharry/ToolMaster)

**A content-addressed skill registry for AI coding agents with LLM-judged loadout evaluation.**

Treats skills as a measured, versioned portfolio instead of individually-selected markdown files. Pins every skill version by SHA-256, bundles them into priority-ordered *loadouts*, and uses an LLM as a blind A/B judge to rank which loadouts actually work on your historical tasks.

```
43 tests green  ·  8/10 LLM-judge attribution on V1 survival test
11 real production skills harvested  ·  342+ external skills audited
Python stdlib only  ·  Zero runtime dependencies  ·  MIT licensed
```

**What makes it novel**:
- **Loadout-vs-loadout LLM eval** — nobody else asks *"does this stack of skills beat that stack on this task type?"* The V1 survival test proved the LLM judge can discriminate between deliberately differentiated loadouts with 8/10 accuracy and coherent per-task reasoning.
- **Content-addressed versioning** — every skill version frozen by SHA-256. Roll back any edit, audit any output, diff any two versions. Like git for skill files.
- **Autonomous GitHub scout** — crawls 19 watched repos + GitHub topics + awesome-list mining, runs a two-layer security audit (static pre-scan + Haiku LLM audit), writes `import`/`extract_techniques`/`reject` proposals. Actually caught real threats: ToS-violation scrapers, MCP supply-chain risks, shell-injection patterns.
- **Multi-agent portability** — same loadout applies across Claude, Cursor, Codex, Aider, Windsurf, Continue, and generic Anthropic Agents targets.
- **Skill dispatch primitive** — `toolmaster delegate` fires a task to a specialist agent with a pinned loadout. 10-50× cheaper than doing it inline with a full Sonnet context.

---

## 🔧 What I like building

- **Developer tooling** — CLIs, dev daemons, things that reduce friction
- **LLM infrastructure** — evaluation, prompt composition, cost-aware orchestration
- **System design** — content addressing, caching, content-hash pipelines
- **Python** — stdlib-first, zero-dependency where possible, proper tests

## 📚 Currently learning

- LLM-as-judge evaluation methodology (blind A/B, position-bias mitigation, reliability)
- Agent orchestration patterns (vs framework lock-in)
- BM25F and other multi-signal ranking for small corpora
- PowerShell + Windows daemon patterns (portability is hard)

## 🤝 Open to

- **AI developer tooling** roles (Cursor, Continue, Aider, Replit, Zed, etc.)
- **Agent infrastructure** at AI-native companies (Anthropic, LangChain, Mastra, CrewAI, LlamaIndex)
- **LLM evaluation** teams (Braintrust, Humanloop, LangSmith, confident-ai)
- **Python / system design** at early-stage startups building developer products
- Remote or Toronto hybrid. Full-time preferred; serious contract welcome.

## 📫 Contact

Open a GitHub issue on [ToolMaster](https://github.com/techieharry/ToolMaster/issues) or reach out via the email on my commits. Happy to talk about agent infrastructure, skill composition, or LLM eval methodology any time.

---

<sub>Every commit on my repos is co-authored with Claude Code (Opus 4.6, 1M context). I build with AI as a collaborator, not as a crutch — pair programming at the architecture and tradeoff level, not auto-complete.</sub>
