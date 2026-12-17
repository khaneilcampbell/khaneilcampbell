## Khaneil Campbell

**AI Solutions Engineer · Forward Deployed Engineer**

[khaneilcampbell.com](https://khaneilcampbell.com) · [LinkedIn](https://www.linkedin.com/in/khaneil-campbell) · contact@khaneilcampbell.com · [Benjaire](https://benjaire.com)

### About

I have spent more than four years supporting the Columbia University community, with earlier IT roles at NYC Health + Hospitals, Montefiore and Buffalo State University. Resolving incidents and service requests for people who need to get back to work taught me to look past the first request to the real problem, and to earn trust with evidence rather than promises.

I bring that same discipline to AI. I build agents and integrations with Claude, MCP, CrewAI and n8n, with validation and human oversight designed in from the start. In Benjaire Flow, Claude drafts every reply but never sends one. In Atlas, nothing changes without my approval and an audit log entry. My approach is simple: solve problems with evidence, automate with intention and build systems people can trust.

*Fix it twice, document it. Ten times, automate it.*

### What I do

- **Discovery and scoping.** Turn a stakeholder's request into requirements I label verified, proposed or needs evidence, before writing code.
- **Agents and LLM integration.** Claude through the Anthropic API and MCP servers, OpenAI as a fallback, CrewAI multi-agent pipelines and n8n workflows wired into real tools like Stripe, Canva, GitHub and email.
- **Integrations and data.** Policy-scoped data APIs over PostgreSQL for n8n and agents, signed workflow-start paths, scheduled jobs, and durable storage for agent outputs.
- **Shipping with guardrails.** Schema validation and citation checks on model output, spend caps, human approval gates, CI tests, secret scanning, CodeQL and strict Content Security Policies.
- **Adoption.** Runbooks, setup guides and knowledge articles written in the Knowledge-Centered Service style I used on the service desk.

### Featured projects

#### [Atlas](https://github.com/khaneilcampbell/ai-ops-atlas): AI operations control plane

- **Problem:** I needed one place to see, plan and run every agent, workflow and repository I operate, without letting agents act unchecked.
- **Built:** A Tauri (Rust + React/TypeScript) Mac app and a Cloudflare Pages web build around Mission Control. A goal is planned and previewed, then waits for my approval before any agent starts. Recent additions include Enterprise Intelligence Phase 1, which adds a company strategy registry, seven corporate functions, a professional profile for every AI and orchestration agent, and mission briefs; an assignment with no outcome, acceptance criteria, profile or granted tool is refused before it is sent. The Task Center now sorts waiting tasks by owner, and replaced weekly tasks close on their own. A Career Execution Agent drafts tailored job materials from an uploaded or saved resume and files them in an Output Library; a Mission heartbeat, a scheduled GitHub Actions timer, re-checks open missions every 15 minutes; Intelligence Evolution Phase 1 adds an AI capability registry, bounded delegation contracts and owner-approved knowledge intake; and Agent Intelligence Reports produce PDF, workbook and in-app reports from one model, with a stated basis for every statement. Earlier work includes a Decision Center that binds each approved action to an exact plan and sends it once, a Library with file signature checks and an in-app PDF reader, and an intelligence gateway with per-agent budgets, an emergency stop and an audit log.
- **Stack:** TypeScript, React, Rust (Tauri), PostgreSQL, Cloudflare Pages, n8n, Claude, OpenAI API, pdf.js.
- **Impact:** Lazy-loaded pages cut the entry bundle from 413 KB to 223 KB gzip, and the first-load split reduced the main chunk from 2,974 KB to 2,001 KB. Verified with 139 test files, Playwright visual checks and CodeQL in CI. A live reports endpoint 500 was traced to a database client behaviour and fixed, with a regression test.

#### [Benjaire Flow](https://benjaire.com/digital/flow): lead handling for small service firms

- **Problem:** Small service firms lose leads in their inbox.
- **Built:** Six importable n8n workflows. Claude sorts each website inquiry and drafts a reply for the owner to approve (it never sends to prospects), with reminders, a weekly digest and error alerts, behind a Cloudflare Worker form with Turnstile.
- **Stack:** n8n, Claude, Cloudflare Workers, Turnstile, Stripe.
- **Impact:** Released as v1.0 with Stripe checkout. 17 test scenarios run before go-live. An eval suite scores the sorting on 60 labeled inquiries: 100% spam and budget accuracy, 98% service match, and 5 of 5 prompt-injection attempts resisted.

#### [Multi-Agent Commerce Pipeline](https://github.com/khaneilcampbell/multi-agent-commerce-pipeline): idea to sale without manual handoffs

- **Problem:** Turning a digital product idea into a sellable listing involved too many manual handoffs.
- **Built:** CrewAI agents on Claude plan the brand and listings, Canva's MCP server produces the designs, and Stripe sells them from a static storefront. The pipeline runs under systemd on a Linux VPS.
- **Stack:** Python, CrewAI, Claude, Canva MCP, Stripe, systemd on Linux VPS.
- **Impact:** New products stay drafts until I approve them, Stripe calls are idempotent, and 58 tests, gitleaks and pip-audit run in CI.

#### [Splunk Brute Force Detection Lab](https://github.com/khaneilcampbell/splunk-bruteforce-detection-lab): detection engineering end to end

- **Problem:** Brute-force logon attempts need to be detected and triaged quickly.
- **Built:** Simulated SMB brute force from Kali against Windows 11, then detected it with a Splunk threshold alert and wrote triage notes automatically in Python through the Splunk REST API.
- **Stack:** Splunk, SPL, Python, Kali, Windows 11, MITRE ATT&CK.
- **Impact:** The alert caught the simulated attack (81 failed logons). Unit tests and step-by-step evidence are included in the repository.

### Recent activity

- **2026-12-16**: Atlas: Enterprise Intelligence Phase 1, with a company strategy registry, corporate functions, agent professional profiles and mission briefs (#727).
- **2026-12-16**: Atlas: removed the Apple Music radio feature and standardized spelling on American English (#726).
- **2026-12-15**: Atlas: Task Center sorts waiting tasks by owner, and replaced weekly tasks close automatically (#720).
- **2026-12-15**: Atlas: Career Execution Agent accepts an uploaded PDF or Word resume, read on the device, and files drafts in the Output Library (#718).
- **2026-12-15**: Atlas: Mission heartbeat, a scheduled GitHub timer that re-checks open missions every 15 minutes (#716).

### Latest on GitHub

<!-- This section is regenerated daily by .github/workflows/update-readme.yml. Edits between the markers are overwritten. -->
<!-- AUTO:REPOS:START -->
**5** public repositories · **4** stars · Top languages: Python, TypeScript, Astro, HTML

| Repository | About | Language | Updated |
|---|---|---|---|
| [**ai-ops-atlas**](https://github.com/khaneilcampbell/ai-ops-atlas) ★1 | Atlas is a secure, observable AI operations control plane that unifies enterprise infrastructure, repositories, business workflows, and autonomous agents into one intelligent operating platform. | TypeScript | 2026-12-17 |
| [**splunk-bruteforce-detection-lab**](https://github.com/khaneilcampbell/splunk-bruteforce-detection-lab) | Security operations lab simulating SMB brute-force attacks, with Splunk detection engineering and automated case triage in Python `blue-team` `cybersecurity` `detection-engineering` `python` | Python | 2026-12-14 |
| [**benjaire.com**](https://github.com/khaneilcampbell/benjaire.com) ★1 | Independent project: static website for Benjaire, a New York company, deployed on GitHub Pages and Cloudflare `accessibility` `cloudflare-pages` `github-pages` `html-css` | Astro | 2026-12-14 |
| [**khaneilcampbell.com**](https://github.com/khaneilcampbell/khaneilcampbell.com) | AI-assisted portfolio site on GitHub Pages with Cloudflare DNS and automated security checks `accessibility` `cloudflare` `github-actions` `github-pages` | HTML | 2026-12-14 |
| [**multi-agent-commerce-pipeline**](https://github.com/khaneilcampbell/multi-agent-commerce-pipeline) ★2 | Multi-agent product pipeline: CrewAI agents on Claude, Canva MCP, and Shopify, deployed on a Linux VPS `ai-agents` `anthropic` `crewai` `mcp` | Python | 2026-11-11 |
<!-- AUTO:REPOS:END -->

### Tech stack

| Area | Tools |
|---|---|
| **AI and agents** | Claude, Claude Code, Anthropic API, OpenAI API, MCP servers and connectors, CrewAI, n8n, Ollama |
| **Languages** | Python, TypeScript, Rust (Tauri), PowerShell, SQL, Splunk SPL |
| **Frontend and testing** | React, Tauri, Playwright visual checks, performance budgets, pdf.js |
| **Data and storage** | PostgreSQL (Supabase), Cloudflare D1 and R2 |
| **Cloud, CI/CD and infrastructure** | GitHub Actions, Cloudflare Workers, Pages and Access, Linux VPS with systemd, Docker, Git |
| **Security and observability** | Splunk Enterprise, CodeQL, gitleaks, pip-audit, Dependabot, CSP, MITRE ATT&CK, NIST incident response |
| **Enterprise IT** | ServiceNow, Confluence, Active Directory, Cisco Duo MFA, ITIL 4, Knowledge-Centered Service |

### Certifications

CompTIA Security+ · ITIL 4 Foundation · HDI KCS Foundation · HDI Customer Service Representative · AI Literacy: Advanced Course for Developers (Columbia University)
