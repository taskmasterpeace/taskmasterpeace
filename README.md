## Robert L. Smith III · Machine King Labs

**AI systems architect and builder.** I take AI from a messy problem to a product people use, and I build the tests that prove the output is right, not just plausible.

Seven years at Deloitte leading a 15-person onshore and offshore team on Fortune 500 Splunk and security programs. Since 2024, founder of [Machine King Labs](https://machinekinglabs.com), where I've shipped 10+ AI products and run the company on my own agentic framework.

### What I build

- **Agentic systems:** the **Presidium agentic framework** runs Machine King Labs: Claude, Codex and local-model agents on several machines, sharing a message bus, a task board, a live log and a custom MCP server, with one human approval queue for anything that ships.
- **Applied AI products:** a police case-analysis assistant that has to cite every claim, a career platform with Stripe billing, real-time voice AI, and a self-hosted log platform.
- **Private AI infrastructure:** a home NVIDIA GPU server that gives every agent local language, voice, image and video models through one gateway.
- **Evaluation first:** Playwright frame-capture rigs, deterministic simulations with replay checks, and golden-file QA gates. If I can't measure it, I don't ship it.

### Open source

| Project | What it is |
|---|---|
| [**LogNog**](https://github.com/taskmasterpeace/lognog) | Self-hosted Splunk alternative: its own query language, ClickHouse, OpenTelemetry intake, alerting, an MCP server. 1,100+ tests, MIT, running in production. |
| [**looper-pack**](https://github.com/taskmasterpeace/looper-pack) | Loop engineering for Claude Code: turn a request into a bounded, self-verifying agent loop. |
| [**coach-pack**](https://github.com/taskmasterpeace/coach-pack) | A panel of fresh-context subagents that grades your UI, plans and features, then helps you fix and re-grade. |
| [**dramatis**](https://github.com/taskmasterpeace/dramatis-audiobook-studio) | Local-first, full-cast audiobook studio: manuscript in, finished audiobook out. Apache-2.0. |
| [**ship-pack**](https://github.com/taskmasterpeace/ship-pack) | Docs and release toolkit for Claude Code: user guides, changelogs, screenshots and a help bot from one brand file. |
| [**Dev-Station**](https://github.com/taskmasterpeace/Dev-Station) | One dashboard for your dev servers, Docker containers and databases. |

### Products (private code, live products)

- [**Hey You're Hired**](https://www.heyyourehired.com/): AI career platform (resume tailoring, cover letters, interview practice, job-mail agent). Next.js, Supabase, Stripe, FastAPI.
- **CaseThread:** AI "second detective" for police investigators, built with a 20-year veteran detective. Source-cited case theory, cite-or-block rules.
- [**TalkAdvantage Pro**](https://www.talkadvantagepro.com/): real-time voice AI meeting assistant.
- [**Director's Palette**](https://directorspal.com): AI image and video studio with its own prompt language, plus a desktop app with local GPU inference.

**Stack:** Python · TypeScript · React / Next.js · FastAPI · Supabase / Postgres · ClickHouse · MCP · Claude · OpenAI · Gemini · Ollama · Docker · Splunk

📫 [robertsmith@machinekinglabs.com](mailto:robertsmith@machinekinglabs.com) · [LinkedIn](https://www.linkedin.com/in/robert-smith-iii/) · [machinekinglabs.com](https://machinekinglabs.com)
