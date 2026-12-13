## Yixian Hu (`@iridite`)

**AI Application & Agent Systems Engineer · Evaluation, Tooling & Human–Agent Interaction**

Building production LLM/Agent applications (`Python` / `TypeScript` / `Databricks`) and researching how humans and coding agents collaborate reliably over long horizons.

---

### Research & Open-Source Projects

| Project | Focus | Summary |
|---|---|---|
| [**`iridyne/replica`**](https://github.com/iridyne/replica) | **Personal Voice Modeling for Coding Agents** | Extracts personal writing habits across punctuation/sentence rhythm, clause structure, and word-frequency log-odds from past emails, notes, and chats; learns tacit preferences from human edit diffs and checks outbound drafts via Claude Code `PostToolUse` hooks (tested against `55` pre-2022 human open-source docs in CI with `0` false alarms). |
| [**`iridyne/akribeia`**](https://github.com/iridyne/akribeia) | **Longitudinal Human–Agent Study & Proposals** | Empirical trace & request-payload study across `1,104` real coding and research sessions (`24.58B` input tokens) with an `8`-entry public falsification ledger (`F-001`–`F-008`), preregistering `4` falsifiable architectural proposals (typed in-flight append vs. rollback halt channels, comprehension-preserving handoff contracts, prompt-vs-schema leverage crossover, and `20`-session rule trial retirement). |
| [**`iridite/slidev-templates`**](https://github.com/iridite/slidev-templates) | **Bilingual Slidev Registry & CLI (`70+★`)** | Schema-validated Slidev presentation template registry, starter CLI, and automated preview builds. |
| [**`iridite/openclawer`**](https://github.com/iridite/openclawer) | **OpenClaw NAS Deployment UI (`40+★`)** | Web deployment console, `ETag` optimistic-locking config management, and plugin lifecycle tooling. |

---

### Selected Merged Upstream PRs

- [**`stablyai/orca#8279`**](https://github.com/stablyai/orca/pull/8279) (`175k+★`) — Fixed unhandled Promise rejection and renderer heap leak on SSH terminal teardown (`+60/−16`, TypeScript / Electron).
- [**`jackwener/OpenCLI#391`**](https://github.com/jackwener/OpenCLI/pull/391) (`30k+★`) — Added browser-auth adapter and 3 Xueqiu/Danjuan CLI commands for coding agents (`+333/−12`, TypeScript).
- [**`confident-ai/deepeval#3801`**](https://github.com/confident-ai/deepeval/pull/3801) (`20k+★`) — Fixed synchronous blocking call inside async MCP evaluations and stale success reason rendering (`+146/−5`, Python).
- [**`langgenius/dify-plugin-sdks#312`**](https://github.com/langgenius/dify-plugin-sdks/pull/312) & [**`dify-official-plugins#3013`**](https://github.com/langgenius/dify-official-plugins/pull/3013) — Fixed embedding `input_type` passthrough loss and raised `deepseek-reasoner` `64k` token cap.

---

### Contact

- **Email:** [iridite@foxmail.com](mailto:iridite@foxmail.com)
- **Research Org:** [@iridyne](https://github.com/iridyne)
- **Site:** [iridite.github.io](https://iridite.github.io/)
