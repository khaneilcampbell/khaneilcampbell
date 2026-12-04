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
| [**Atlas**](https://github.com/khaneilcampbell/ai-ops-atlas) | I needed one place to see and run every agent, workflow and repository I operate. Built a Tauri (Rust + React/TypeScript) Mac app and a Cloudflare Pages web build, with a Mission Control surface where I plan, approve and delegate goals to agents. Natural-language Mission Control gives one conversation box: Atlas plans a goal, previews the agents and execution graph, waits for my approval, and only then starts it, with validated results that require real n8n executions and sourced deliverables. The Intelligent Command Center (Intelligence Core, Phases 1–9) adds one typed operational state built from the systems that own each fact, executive answers that cite verified Atlas data, explainable agent dispatch, organizational knowledge search, strategy meetings, scenario planning, organizational learning, and city-wide incident coordination where sensitive fixes are approval-gated tasks. Phase 9 autonomous operations correlate incidents and run read-only recovery playbooks under per-playbook policy, with an emergency stop and a redacted audit trail. Organizational missions (Phases 1–3) add department contracts over the agent registry, a mission state machine with dependency-aware task graphs, approval gates and review loops, and a Missions panel in Mission Control to plan, approve, follow and accept missions. Live dispatch to n8n sits behind a feature switch (off unless enabled), and grants and approvals still gate every task. Agent Organization 2.0 reorganized the agents into seven teams with one owner per automation. The Repository Intelligence agent sends one Claude request per run, validates the JSON against a schema, drops citations the model invented and enforces per-run and monthly spend caps. Latest: an On-demand Run button on agent panels opens a task picker and a Preview that checks readiness, sensitive asks and autonomy level before anything starts; the Executive Intelligence Director caps model calls per mission (12) and stops sending after 72 hours, with honest department adapters that block work with no published n8n step; the Agents › Sheet view shows the Agent Registry Google Sheet inside Atlas, read-only; and lazy-loaded pages cut the entry bundle from 413 KB to 223 KB gzip. Earlier additions: a PostgreSQL data foundation with a policy-scoped data API for n8n and agents, where agent changes to records become approvals rather than overwrites; a Task Center path that starts two n8n workflows through signed, allow-listed requests with input checks, daily caps and idempotency keys; and an Atlas Executive control plane (Phase 1) that orchestrates goals with bounded lifecycles, action-bound approvals and authenticated result callbacks. Persistent agent memory lets agents check existing work before acting. A Command Center System Health Check mission runs a daily n8n workflow with read-only checks, fixed-rule findings, at most one spend-capped Claude Haiku call, and PDF, Excel and Markdown reports with a run record. A Benjaire Product Discovery mission has an agent read the public benjaire.com site and draft a product opportunity brief for my review, with the n8n workflow run by hand. Apple Music radio in the web header uses developer tokens signed server-side, so the private key never reaches the page. Workflow Intelligence Design mode lets me draft a goal's workflow as a sequential plan of agent steps and approval checkpoints on the execution canvas, with saved numbered draft revisions and a Preview that validates the steps without calling anything. Write actions are audit-logged. 139 test files, Playwright visual checks, a performance budget and CodeQL run in CI, and every merge ships a signed build. | 
| [**Benjaire Flow**](https://benjaire.com/digital/flow) | Small service firms lose leads in their inbox. Built six importable n8n workflows: Claude sorts each website inquiry and drafts a reply for the owner to approve (it never sends to prospects), with reminders, a weekly digest and error alerts behind a Cloudflare Worker form with Turnstile. 17 test scenarios run before go-live, and an eval suite scores the sorting on 60 labeled inquiries: 100% spam and budget accuracy, 98% service match, 5 of 5 prompt-injection attempts resisted. Released as v1.0 with Stripe checkout. |
| [**Multi-Agent Commerce Pipeline**](https://github.com/khaneilcampbell/multi-agent-commerce-pipeline) | Take a digital product from idea to sale without manual handoffs. CrewAI agents on Claude plan the brand and listings, Canva's MCP server makes the designs, and Stripe sells them from a static storefront, run by systemd on a Linux VPS. New products stay drafts until I approve them, Stripe calls are idempotent, and 58 tests, gitleaks and pip-audit run in CI. |
| [**Splunk Brute Force Detection Lab**](https://github.com/khaneilcampbell/splunk-bruteforce-detection-lab) | Detection and observability from end to end. Simulated SMB brute force from Kali on Windows 11, caught it with a Splunk threshold alert (81 failed logons) and wrote triage notes automatically in Python through the Splunk REST API, with unit tests and step-by-step evidence |

### Recent activity

- **2026-12-04** — Atlas: On-demand Run for AI agents, with a task picker and a Preview that checks readiness and autonomy before anything starts (#623).
- **2026-12-04** — Atlas: Executive Intelligence Director hardening: per-mission model-call and 72-hour limits, honest department adapters, and agent readiness status (#613), plus lower autonomy for three agents after review (#620).
- **2026-12-04** — Atlas: Agents › Sheet, a read-only view of the Agent Registry Google Sheet inside Atlas (#621).
- **2026-12-04** — Atlas: Life Strategy Center Phase 1 and Benjaire strategic objectives as inactive proposals (#616, #617).
- **2026-12-04** — Atlas: lazy-loaded pages cut the entry bundle from 413 KB to 223 KB gzip and first map draw from 1794 ms to 1401 ms at desktop width (#615).

### Latest on GitHub

<!-- This section is regenerated daily by .github/workflows/update-readme.yml. Edits between the markers are overwritten. -->
<!-- AUTO:REPOS:START -->
**5** public repositories · **4** stars · Top languages: Python, TypeScript, Astro, HTML

| Repository | About | Language | Updated |
|---|---|---|---|
| [**ai-ops-atlas**](https://github.com/khaneilcampbell/ai-ops-atlas) ★1 | Atlas is a secure, observable AI operations control plane that unifies enterprise infrastructure, repositories, business workflows, and autonomous agents into one intelligent operating platform. | TypeScript | 2026-12-04 |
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
