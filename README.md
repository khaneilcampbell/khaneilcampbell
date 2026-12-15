## Khaneil Campbell

**AI Solutions Engineer · Forward Deployed Engineer**

[khaneilcampbell.com](https://khaneilcampbell.com) · [LinkedIn](https://www.linkedin.com/in/khaneil-campbell) · contact@khaneilcampbell.com · [Benjaire](https://benjaire.com)

### About

I have spent more than four years supporting the Columbia University community, with earlier IT roles at NYC Health + Hospitals, Montefiore and Buffalo State University. Resolving incidents and service requests for people who need to get back to work taught me to look past the first request to the real problem, and to earn trust with evidence rather than promises.

I bring that same discipline to AI. I build agents and integrations with Claude, MCP, CrewAI and n8n, with validation and human oversight designed in from the start. In Benjaire Flow, Claude drafts every reply but never sends one. In Atlas, nothing changes without my approval and an audit log entry. My approach is simple: solve problems with evidence, automate with intention and build systems people can trust.

*Fix it twice, document it. Ten times, automate it.*

### What I do

- **Discovery and scoping.** Turn a stakeholder's request into requirements I label verified, proposed or needs evidence, before writing code.
- **Agents and LLM integration.** Claude through the Anthropic API and MCP servers, CrewAI multi-agent pipelines and n8n workflows wired into real tools like Stripe, Canva, GitHub and email.
- **Integrations and data.** Policy-scoped data APIs over PostgreSQL for n8n and agents, signed workflow-start paths, and durable storage for agent outputs.
- **Shipping with guardrails.** Schema validation and citation checks on model output, spend caps, human approval gates, CI tests, secret scanning, CodeQL and strict Content Security Policies.
- **Adoption.** Runbooks, setup guides and knowledge articles written in the Knowledge-Centered Service style I used on the service desk.

### Selected work

| Project | Problem → what I built → how it's verified → outcome |
|---|---|
| [**Atlas**](https://github.com/khaneilcampbell/ai-ops-atlas) | I needed one place to see and run every agent, workflow and repository I operate. Built a Tauri (Rust + React/TypeScript) Mac app and a Cloudflare Pages web build around Mission Control: a natural-language goal is planned and previewed, then waits for my approval before any agent starts. Latest additions (Dec 14): a Library document workspace with file signature checks (a file must match its claimed type), an in-app PDF reader with find and selectable text, a PowerPoint slide viewer and pinned documents. An Intelligence Inbox validator and dry run checks Claude handoffs for schema, evidence, secrets, duplicates and read-first rules, without writing to any database. Business Operations step 5 adds seven separate KPI layers to agent work reports (a layer Atlas cannot read is shown as such, not as zero), with commercial outcomes marked "Not recorded yet" until a verified sales ledger is read, and a learning loop that calibrates forecasts only from verified past outcome checks. A Path to First Revenue milestone is set at $100 from 5 paying customers within 30 days, with the $50 budget ceiling unchanged. A Task Center crash on decision approvals is fixed, with a regression test. Earlier addition (Dec 13): a Decision Center in Mission Control. Each decision is a proposal bound to an exact action plan, with labelled costs and risks. Once I approve it, each action is sent once, and an n8n workflow opens a draft PR on khaneilcampbell.com and reports back with a nonce-checked report. Atlas then verifies that draft on GitHub through a read-only, allowlisted path and records my merge as accepted before closing the decision with an outcome. The send path stays off until a live flag is set. Earlier additions (Dec 10–11): a Business Operations activation with a Path to First Revenue mission that models costs, break-even and go/no-go before any spend, four commercial skills (profitability modeling, commercial viability, revenue performance and outcome evaluation) with recommend-only grants, and a Passion Product 001 commerce initiative with 0–100 opportunity scoring, an 11-step lifecycle and a $50 budget ceiling where I approve every commercial action. Also ready-made mission templates, agent assignment that hands a step to a capable backup when the usual lead can't do it, and a run ledger health check that compares n8n executions with runs recorded in Atlas. A Dec 7 bug that refused run recording for goal-linked runs was traced to a Postgres array-parameter issue and fixed, with a real-Postgres test in CI and a written incident report. Earlier additions (Dec 10): a learning loop that saves a fixed-rule evaluation of each finished mission step and the agents' own lessons as unverified records, with dry runs excluded and no automatic changes to prompts, limits or permissions; and Intelligence 2.0 work that selects the simplest execution strategy for each plan, scopes mission memory to each mission's areas, prevents duplicate live sends, enforces a server-side autonomy ceiling, and counts a deliverable as verified only after my acceptance or an independent review. Also an intelligence gateway that decides every Claude call before it runs, with per-agent budgets, an emergency stop, run limits, fail-closed behavior and an audit log; a Skills Engine with a skill registry, authorization, dry-run-first skill runs with recorded evidence, and a Skill Runner for research skills, with Claude web search enabled for research calls; and an Intel Explorer with six views (architecture, agent network, memory, execution flows, missions and system health) plus an optional 3D view. Earlier additions: a production audit that added nightly encrypted database backups with a restore drill, health checks that flag n8n workflows keeping no failed runs, and a first-load split that moved the 3D engine out of the main download; an on-demand Run action that starts allow-listed n8n workflows through a signed, capped start; strategic objective tracking and six-step outcome checks that count only verified results; a Memory Intelligence Center where missions pull in relevant memory; 21 agent mission contracts that name each agent's plays, approvals and handoffs; agent work reports with PDF and workbook exports for every run; and Nina, a website engineer agent with a website reliability monitor. Also Living City, an agent simulation (simulation only), and Atlas Compass, a life-strategy dashboard built from recorded figures. Verified with 139 test files, Playwright visual checks and CodeQL in CI. Outcome: lazy-loaded pages cut the entry bundle from 413 KB to 223 KB gzip, and the first-load split reduced the main chunk from 2,974 KB to 2,001 KB. Stack: TypeScript, React, Rust (Tauri), PostgreSQL, Cloudflare Pages, n8n, Claude, pdf.js. |
| [**Benjaire Flow**](https://benjaire.com/digital/flow) | Small service firms lose leads in their inbox. Built six importable n8n workflows: Claude sorts each website inquiry and drafts a reply for the owner to approve (it never sends to prospects), with reminders, a weekly digest and error alerts behind a Cloudflare Worker form with Turnstile. 17 test scenarios run before go-live, and an eval suite scores the sorting on 60 labeled inquiries: 100% spam and budget accuracy, 98% service match, 5 of 5 prompt-injection attempts resisted. Released as v1.0 with Stripe checkout. |
| [**Multi-Agent Commerce Pipeline**](https://github.com/khaneilcampbell/multi-agent-commerce-pipeline) | Take a digital product from idea to sale without manual handoffs. CrewAI agents on Claude plan the brand and listings, Canva's MCP server makes the designs, and Stripe sells them from a static storefront, run by systemd on a Linux VPS. New products stay drafts until I approve them, Stripe calls are idempotent, and 58 tests, gitleaks and pip-audit run in CI. |
| [**Splunk Brute Force Detection Lab**](https://github.com/khaneilcampbell/splunk-bruteforce-detection-lab) | Detection and observability from end to end. Simulated SMB brute force from Kali on Windows 11, caught it with a Splunk threshold alert (81 failed logons) and wrote triage notes automatically in Python through the Splunk REST API, with unit tests and step-by-step evidence |

### Recent activity

- **2026-12-14** — Atlas: Library document workspace with file signature checks, an in-app PDF reader, a PowerPoint slide viewer and pinned documents (#700).
- **2026-12-14** — Atlas: Intelligence Inbox validator and dry run for Claude handoffs, checking schema, evidence, secrets and duplicates without writing to any database (#697).
- **2026-12-14** — Atlas: Business Operations step 5, with seven KPI layers in agent work reports and a learning loop that calibrates forecasts only from verified outcome checks (#705).
- **2026-12-14** — Atlas: fixed a Task Center crash on decision approvals, with a regression test (#705).
- **2026-12-13** — Atlas: Decision Center in Mission Control, with proposals bound to exact action plans, send-once approved actions and outcomes checked on GitHub, behind a feature flag (#696).

### Latest on GitHub

<!-- This section is regenerated daily by .github/workflows/update-readme.yml. Edits between the markers are overwritten. -->
<!-- AUTO:REPOS:START -->
**5** public repositories · **4** stars · Top languages: Python, TypeScript, Astro, HTML

| Repository | About | Language | Updated |
|---|---|---|---|
| [**ai-ops-atlas**](https://github.com/khaneilcampbell/ai-ops-atlas) ★1 | Atlas is a secure, observable AI operations control plane that unifies enterprise infrastructure, repositories, business workflows, and autonomous agents into one intelligent operating platform. | TypeScript | 2026-12-15 |
| [**splunk-bruteforce-detection-lab**](https://github.com/khaneilcampbell/splunk-bruteforce-detection-lab) | Security operations lab simulating SMB brute-force attacks, with Splunk detection engineering and automated case triage in Python `blue-team` `cybersecurity` `detection-engineering` `python` | Python | 2026-12-14 |
| [**benjaire.com**](https://github.com/khaneilcampbell/benjaire.com) ★1 | Independent project: static website for Benjaire, a New York company, deployed on GitHub Pages and Cloudflare `accessibility` `cloudflare-pages` `github-pages` `html-css` | Astro | 2026-12-14 |
| [**khaneilcampbell.com**](https://github.com/khaneilcampbell/khaneilcampbell.com) | AI-assisted portfolio site on GitHub Pages with Cloudflare DNS and automated security checks `accessibility` `cloudflare` `github-actions` `github-pages` | HTML | 2026-12-14 |
| [**multi-agent-commerce-pipeline**](https://github.com/khaneilcampbell/multi-agent-commerce-pipeline) ★2 | Multi-agent product pipeline: CrewAI agents on Claude, Canva MCP, and Shopify, deployed on a Linux VPS `ai-agents` `anthropic` `crewai` `mcp` | Python | 2026-11-11 |
<!-- AUTO:REPOS:END -->

### Stack

| Area | Tools |
|---|---|
| **AI and agents** | Claude, Claude Code, Anthropic API, MCP servers and connectors, CrewAI, n8n |
| **Languages** | Python, TypeScript, Rust (Tauri), PowerShell, SQL, Splunk SPL |
| **Frontend and testing** | React, Apple MusicKit, Playwright visual checks, performance budgets, pdf.js |
| **Data and storage** | PostgreSQL (Supabase), Cloudflare D1 and R2 |
| **Cloud, CI/CD and infrastructure** | GitHub Actions, Cloudflare Workers, Pages and Access, Linux VPS with systemd, Docker, Git |
| **Security and observability** | Splunk Enterprise, CodeQL, gitleaks, pip-audit, Dependabot, CSP, MITRE ATT&CK, NIST incident response |
| **Enterprise IT** | ServiceNow, Confluence, Active Directory, Cisco Duo MFA, ITIL 4, Knowledge-Centered Service |

### Certifications

CompTIA Security+ · ITIL 4 Foundation · HDI KCS Foundation · HDI Customer Service Representative · AI Literacy: Advanced Course for Developers (Columbia University)
