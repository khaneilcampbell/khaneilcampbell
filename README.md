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
| [**Atlas**](https://github.com/khaneilcampbell/ai-ops-atlas) | I needed one place to see and run every agent, workflow and repository I operate. Built a Tauri (Rust + React/TypeScript) Mac app and a Cloudflare Pages web build around Mission Control: a natural-language goal is planned and previewed, then waits for my approval before any agent starts. Latest additions: a production audit that added nightly encrypted database backups with a restore drill, health checks that flag n8n workflows keeping no failed runs, and a first-load split that moved the 3D engine out of the main download; an on-demand Run action that starts allow-listed n8n workflows through a signed, capped start and sends everything else to Mission Control for planning and approval; strategic objective tracking that links objectives to goals, missions and measured results; six-step outcome checks that count only verified results; a Product Discovery Factory with stage checks and evidence; and a weekly business review. Recent additions: a Memory Intelligence Center with readable memory cards, a review queue and Ask Memory, where missions pull in relevant memory and record how it was used; 21 agent mission contracts that name each agent's plays, approvals and handoffs, with run records attributed to them; and capped Claude steps for four more agents, published in n8n. Earlier additions: agent work reports, with a Work report tab for each agent (runs per day and hour, place in the organization, workflow diagrams, suggestions) and a PDF and workbook for every run; every agent's n8n and GitHub runs recorded in the Atlas database; an executive overview with source health and evidence-only KPIs; and Nina, a website engineer agent with a website reliability monitor, a dashboard, delegated website work through Organizational Missions, and six n8n jobs published. Also Living City, an agent simulation with a lifestyle engine (simulation only); Atlas Compass, a life-strategy dashboard built from recorded figures, with objective tracking, a decision queue and scheduled report drafts; and an Intelligence Library with native JSON, Markdown, Excel, Word, code, HTML and SVG viewers and proposed tasks that wait for approval. Earlier work includes a Repository Intelligence agent that validates Claude output against a schema and enforces spend caps, a PostgreSQL data API that turns agent record changes into approvals, signed and allow-listed n8n workflow starts, and a read-only Data & Intelligence health check. Verified with 139 test files, Playwright visual checks and CodeQL in CI. Outcome: lazy-loaded pages cut the entry bundle from 413 KB to 223 KB gzip, and the first-load split reduced the main chunk from 2,974 KB to 2,001 KB. Stack: TypeScript, React, Rust (Tauri), PostgreSQL, Cloudflare Pages, n8n, Claude. |
| [**Benjaire Flow**](https://benjaire.com/digital/flow) | Small service firms lose leads in their inbox. Built six importable n8n workflows: Claude sorts each website inquiry and drafts a reply for the owner to approve (it never sends to prospects), with reminders, a weekly digest and error alerts behind a Cloudflare Worker form with Turnstile. 17 test scenarios run before go-live, and an eval suite scores the sorting on 60 labeled inquiries: 100% spam and budget accuracy, 98% service match, 5 of 5 prompt-injection attempts resisted. Released as v1.0 with Stripe checkout. |
| [**Multi-Agent Commerce Pipeline**](https://github.com/khaneilcampbell/multi-agent-commerce-pipeline) | Take a digital product from idea to sale without manual handoffs. CrewAI agents on Claude plan the brand and listings, Canva's MCP server makes the designs, and Stripe sells them from a static storefront, run by systemd on a Linux VPS. New products stay drafts until I approve them, Stripe calls are idempotent, and 58 tests, gitleaks and pip-audit run in CI. |
| [**Splunk Brute Force Detection Lab**](https://github.com/khaneilcampbell/splunk-bruteforce-detection-lab) | Detection and observability from end to end. Simulated SMB brute force from Kali on Windows 11, caught it with a Splunk threshold alert (81 failed logons) and wrote triage notes automatically in Python through the Splunk REST API, with unit tests and step-by-step evidence |

### Recent activity

- **2026-12-08** — Atlas: production audit (#654) adds nightly encrypted database backups with a restore drill, plus health checks for n8n workflows.
- **2026-12-08** — Atlas: on-demand Run starts allow-listed n8n workflows through signed, capped starts, alongside strategic objective tracking and six-step outcome checks (#661).
- **2026-12-07** — Atlas: Memory Intelligence Center (#652), with readable memory cards, a review queue, Ask Memory, and mission retrieval that logs how relevant memory is used.
- **2026-12-07** — Atlas: 21 agent mission contracts (#649), covering plays, approvals, limits and handoffs between agents, with run records attributed to each contract play.
- **2026-12-07** — Atlas: capped Claude steps for four more agents, with their n8n workflows published (#648).

### Latest on GitHub

<!-- This section is regenerated daily by .github/workflows/update-readme.yml. Edits between the markers are overwritten. -->
<!-- AUTO:REPOS:START -->
**5** public repositories · **4** stars · Top languages: Python, TypeScript, Astro, HTML

| Repository | About | Language | Updated |
|---|---|---|---|
| [**ai-ops-atlas**](https://github.com/khaneilcampbell/ai-ops-atlas) ★1 | Atlas is a secure, observable AI operations control plane that unifies enterprise infrastructure, repositories, business workflows, and autonomous agents into one intelligent operating platform. | TypeScript | 2026-12-08 |
| [**khaneilcampbell.com**](https://github.com/khaneilcampbell/khaneilcampbell.com) | AI-assisted portfolio site on GitHub Pages with Cloudflare DNS and automated security checks `accessibility` `cloudflare` `github-actions` `github-pages` | HTML | 2026-12-04 |
| [**splunk-bruteforce-detection-lab**](https://github.com/khaneilcampbell/splunk-bruteforce-detection-lab) | Security operations lab simulating SMB brute-force attacks, with Splunk detection engineering and automated case triage in Python `blue-team` `cybersecurity` `detection-engineering` `python` | Python | 2026-11-23 |
| [**benjaire.com**](https://github.com/khaneilcampbell/benjaire.com) ★1 | Independent project: static website for Benjaire, a New York company, deployed on GitHub Pages and Cloudflare `accessibility` `cloudflare-pages` `github-pages` `html-css` | Astro | 2026-11-17 |
| [**multi-agent-commerce-pipeline**](https://github.com/khaneilcampbell/multi-agent-commerce-pipeline) ★2 | Multi-agent product pipeline: CrewAI agents on Claude, Canva MCP, and Shopify, deployed on a Linux VPS `ai-agents` `anthropic` `crewai` `mcp` | Python | 2026-11-11 |
<!-- AUTO:REPOS:END -->

### Stack

| Area | Tools |
|---|---|
| **AI and agents** | Claude, Claude Code, Anthropic API, MCP servers and connectors, CrewAI, n8n |
| **Languages** | Python, TypeScript, Rust (Tauri), PowerShell, SQL, Splunk SPL |
| **Frontend and testing** | React, Apple MusicKit, Playwright visual checks, performance budgets |
| **Data and storage** | PostgreSQL (Supabase), Cloudflare D1 and R2 |
| **Cloud, CI/CD and infrastructure** | GitHub Actions, Cloudflare Workers, Pages and Access, Linux VPS with systemd, Docker, Git |
| **Security and observability** | Splunk Enterprise, CodeQL, gitleaks, pip-audit, Dependabot, CSP, MITRE ATT&CK, NIST incident response |
| **Enterprise IT** | ServiceNow, Confluence, Active Directory, Cisco Duo MFA, ITIL 4, Knowledge-Centered Service |

### Certifications

CompTIA Security+ · ITIL 4 Foundation · HDI KCS Foundation · HDI Customer Service Representative · AI Literacy: Advanced Course for Developers (Columbia University)
