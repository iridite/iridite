## Yixian Hu (`@iridite`)

**AI Platform & Agent Systems Engineer · Eval, Harness & Runtime**

Building production LLM/Agent systems (`Python` / `TypeScript` / `Databricks`) with deterministic runtime guardrails, leak-free evaluation gates, and empirical checks on human–agent collaboration.

---

### Research & Open-Source Projects

| Project | Focus | Summary |
|---|---|---|
| [**`iridyne/replica`**](https://github.com/iridyne/replica) | **Personal Voice & Identity Replica** | Compiles past emails, notes, and chat logs into a personal voice and identity profile with medium-tier trust and scene isolation so coding agents draft in your register without leaking private context or dropping numbers/links (`0/24` false alarms on pre-2022 open-source prose in CI). |
| [**`iridyne/akribeia`**](https://github.com/iridyne/akribeia) | **Longitudinal Human–Agent Study & Proposals** | Empirical trace study across `1,104` real coding-agent sessions (`24.58B` input tokens): showed `60%` of mid-run interrupts append context rather than report errors and naive before/after harness checks hit `41.6%` false positives under task autocorrelation (cut to `5.6%` via randomized alternating paired permutation tests). |
| [**`iridite/slidev-templates`**](https://github.com/iridite/slidev-templates) | **Bilingual Slidev Registry & CLI (`70+★`)** | Schema-validated Slidev presentation template registry, starter CLI, and automated bilingual CI builds. |
| [**`iridite/openclawer`**](https://github.com/iridite/openclawer) | **OpenClaw NAS Deployment Console (`40+★`, `160+` FPK downloads)** | Zero-framework Node.js control plane for fnOS: token-injected reverse proxy, gateway lifecycle & config migration, LAN/API-key boundaries, and path-bounded backup/upgrade hooks. |

---

### Selected Merged Upstream PRs

- [**`stablyai/orca#8279`**](https://github.com/stablyai/orca/pull/8279) (`190k+★`) — Fixed unhandled Promise rejection and renderer heap leak on SSH terminal teardown (`+60/−16`, TypeScript / Electron).
- [**`jackwener/OpenCLI#391`**](https://github.com/jackwener/OpenCLI/pull/391) (`30k+★`) — Added browser-auth adapter and 3 Xueqiu/Danjuan CLI commands for coding agents (`+333/−12`, TypeScript).
- [**`confident-ai/deepeval#3801`**](https://github.com/confident-ai/deepeval/pull/3801) (`20k+★`) — Fixed synchronous blocking call inside async MCP evaluations and stale success reason rendering (`+146/−5`, Python).
- [**`langgenius/dify-plugin-sdks#312`**](https://github.com/langgenius/dify-plugin-sdks/pull/312) & [**`dify-official-plugins#3013`**](https://github.com/langgenius/dify-official-plugins/pull/3013) — Fixed embedding `input_type` passthrough loss and raised `deepseek-reasoner` `64k` token cap.
- [**`StaysUp/agentbus#390`**](https://github.com/StaysUp/agentbus/pull/390) & [**`taskdeskdev/taskdesk#4422`**](https://github.com/taskdeskdev/taskdesk/pull/4422) — Merged credential header redaction (`Go`) and agent stuck-state classification (`TypeScript`).

---

### Contact

- **Email:** [iridite@foxmail.com](mailto:iridite@foxmail.com)
- **Research Org:** [@iridyne](https://github.com/iridyne)
- **Site:** [iridite.github.io](https://iridite.github.io/)
