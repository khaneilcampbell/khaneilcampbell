## Khaneil Campbell

**AI Solutions Engineer · Forward Deployed Engineer**

[khaneilcampbell.com](https://khaneilcampbell.com) · [LinkedIn](https://www.linkedin.com/in/khaneil-campbell) · contact@khaneilcampbell.com · [Benjaire](https://benjaire.com)

### About

I have spent more than four years supporting the Columbia University community, with earlier IT roles at NYC Health + Hospitals, Montefiore and Buffalo State University. Resolving incidents and service requests for people who need to get back to work taught me to look past the first request to the real problem, and to earn trust with evidence rather than promises.

I bring that same discipline to AI. I build agents and integrations with Claude, MCP, CrewAI and n8n, with validation and human oversight designed in from the start. In Benjaire Flow, Claude drafts every reply but never sends one. In Atlas, nothing changes without my approval and an audit log entry. My approach is simple: solve problems with evidence, automate with intention and build systems people can trust.

*Fix it twice, document it. Ten times, automate it.*

### What I do

- **Discovery and scoping.** Turn a stakeholder's request into requirements I label verified, proposed or needs evidence, before writing code.
- **Agents and LLM integration.** Claude through the Anthropic API and MCP servers, OpenAI as a fallback, Gemini on a free tier for pilot agents, CrewAI multi-agent pipelines and n8n workflows wired into real tools like Stripe, Canva, GitHub and email.
- **Integrations and data.** Policy-scoped data APIs over PostgreSQL for n8n and agents, read-only context bridges for external AI assistants, signed workflow-start paths, scheduled jobs, retrieval evaluations, and durable storage for agent outputs.
- **Shipping with guardrails.** Schema validation and citation checks on model output, fact-checking of sourced results, spend caps, human approval gates, deterministic eval suites in CI, CI tests, secret scanning, CodeQL and strict Content Security Policies.
- **Adoption.** Runbooks, setup guides and knowledge articles written in the Knowledge-Centered Service style I used on the service desk.

### Featured projects

#### [Atlas](https://github.com/khaneilcampbell/ai-ops-atlas): AI operations control plane

- **Problem:** I needed one place to see, plan and run every agent, workflow and repository I operate, without letting agents act unchecked.
- **Built:** A Tauri (Rust + React/TypeScript) Mac app and a Cloudflare Pages web build around Mission Control. A goal is planned and previewed, then waits for my approval before any agent starts. Latest work (Jan 1–2) includes:
  - a Fix with Claude flow that opens a confirm dialog and a pre-filled Claude Code session, so nothing starts until I approve it, with one live request per item and a daily cap;
  - an agent tool sandbox: a hash-pinned harness with no network access, an AST-based static checker in CI, and a price-evidence tool that runs inside it, off by default;
  - mission reports that carry sources, a confidence statement and a next step, and ops crew results that state their labels, confidence and recommendation;
  - a no-AI, no-tool Oracle runtime check that any agent can run at $0, with no model calls;
  - crews that no longer re-send work that failed its own checks, and that keep the named failed checks on the step;
  - Oracle worker findings that enter operational memory only after a six-rule accuracy filter, and cloud worker reports that state their confidence and basis (RELIABILITY-001 Phase 3).

  Work from Dec 27–31 includes:
  - a daily 8 AM executive assessment that runs under standing approval, with a findings ledger that follows each finding across assessments;
  - a Learning Library (L-1 to L-3) with an Add a book screen;
  - KNOW-001 steps 1–4: a skill standard, vault sync v2, a Refresh vault button and cloud knowledge search;
  - crews that try Claude Haiku first with free Gemini as backup, hold failing cloud job kinds and ask to raise a mission budget instead of stopping, and report which checks failed and why;
  - a free rules check on every live mission result (RELIABILITY-001 Phase 3);
  - service-limit gauge tiles in Intel, exposed through the API;
  - ready-made Oracle worker images for faster rebuilds;
  - a read-only executive assessment that reads Atlas's records with SELECT only, computes production gaps in code and uses Gemini on the free tier to rank them; each finding carries its evidence, owner and approval, and unread sources are flagged rather than reported as clean;
  - an owner route for agent AI settings with validation, revision history and rollback, plus per-job AI history and a mission cost preview;
  - a mission outcome view that shows what was requested, what really ran, and which products are verified or still need review;
  - accepted live missions filed as Markdown reports in the Library, with dry runs never filed;
  - a ready-made mission chip for the executive assessment, and a fix to a plan cost estimate with every ready-made plan now tested;
  - a gated manual workflow for rebuilding the Oracle worker, which refuses any plan other than replacing the worker VM.

  Work from Dec 20–26 includes:
  - a Knowledge review import that reads files, pasted text and links on the device, screens each passage, and links batches to a mission or objective so mission runs favor that knowledge;
  - Compass objective creation: a New objective form on the Compass header and in Business > Goals, with up to three suggested objectives per area drawn from existing records, and autofill for fields left untouched;
  - crew runs that check free-tier Gemini quota for every agent before the first call, stop Gemini retries before the crew's own time limit, and report a crew timeout plainly;
  - an Oracle Cloud worker heartbeat that names the commit its image was built from, so the code a VM is running can be traced;
  - a release bundle with a goal picker in Mission Control and status words on mission rows, production line and meetings, where "Verified successful" appears only with a successful receipt, and an engine that refuses a mission with neither a goal nor a stated reason;
  - one daily briefing on Mission Control (Act / Read columns), which also fixed a bug where accepted missions were never counted;
  - grouped header search across goals, missions, tasks, Library documents and agents, with a Library sidebar entry;
  - a faster map build that indexes paving and street pieces, with the same output;
  - every new mission naming its goal or recording why it has none, with a goal card showing each objective's missions and receipts;
  - a workforce mission scorecard that rates each AI agent on eight weighted competencies and an autonomy readiness level, using mission records only, with competencies that lack evidence shown as unverified;
  - a learning ledger where every lesson needs traceable evidence before it can be verified, with a record of its lifecycle, approvals and outcomes;
  - a structured documentation-audit method for evals, where every claim is numbered and must carry an exact quote that code checks;
  - an Ask box that understands everyday wording, with a Claude Haiku fallback that only names work from a fixed list; the engine still plans and I still approve;
  - Mission Receipts, a derived record of what each mission did and proved, with cloud worker reports rechecked against Atlas's own records;
  - a real-world execution pilot with Firecrawl and Playwright tools, risk classes and approval binding, and a browser check that runs within a 384 MB container limit;
  - CrewAI agents that work in steps, choosing read-only Atlas tools as they go, and research agents that search the web through the site with signed results;
  - a simpler workspace: one "Needs you" list, an Ask box that turns a request into a plan for approval, a guided tutorial, and Executive, Operator and Engineer views;
  - a repository health report agent on an Oracle Cloud worker, with a worker status card and a rule that every claim must cite a fact;
  - a Benjaire marketing studio with founder approval tied to each file's checksum, an emergency publishing pause and a first campaign, with posting kept manual until an account is connected;
  - Gemini free-tier pilot agents running graded practical missions, with a seven-day pilot;
  - an "Is Atlas working?" observability view and a telemetry export with daily span caps and a circuit breaker;
  - agent reports in the Library rebuilt when a merge changes an agent.

  Earlier work includes a CrewAI runtime (1.15) in shadow mode, with every model call routed through an Atlas transport, code-checked outputs, spend, call, time and rate limits, and evidence provenance; mission retrieval that ranks cited Atlas memory by task; an agent certification framework with exams, expiry and suspension, backed by 199 Promptfoo cases that run in CI without model calls; a read-only Context Bridge that gives ChatGPT a redacted context pack; a verification gate for sourced mission results; live finance review steps in n8n; Atlas Studio, a validated and revisioned sidebar configuration with undo/redo and restore; and an intelligence gateway with per-agent budgets, an emergency stop and an audit log.
- **Stack:** TypeScript, React, Rust (Tauri), PostgreSQL, Cloudflare Pages and Workers (D1, R2), Oracle Cloud, Terraform, systemd, n8n, Claude, OpenAI API, Gemini API, CrewAI, Promptfoo, Langfuse, Playwright, Firecrawl, Serper, pdf.js, GitHub Actions.
- **Impact:** The executive assessment runs on Gemini's free tier with no paid fallback, and its findings are checked against Atlas's own records. Lazy-loaded pages cut the entry bundle from 413 KB to 223 KB gzip, and the first-load split reduced the main chunk from 2,974 KB to 2,001 KB. Verified with 139 test files, Playwright visual checks and CodeQL in CI. On its own 56-query labeled retrieval set, mission retrieval recall@5 rose from 0.236 to 0.888 with zero unauthorized results across the tested methods. A live Gemini pilot run passed two of three agents on a practical rubric (93.3 and 90.0) and did not pass the third (66.7), at $0 on the free tier. A systemd start timeout that stopped the new Oracle worker from sending heartbeats was fixed. The CrewAI shadow run passes with scripted answers at no model cost; it is not yet wired into the live site or workflows. The map build for a 300-repository catalog went from about 2.8 s to about 1 s in the cloud container.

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

- **2027-01-02**: Fix with Claude hands repairs to a pre-filled Claude Code session behind a confirm step, with one live request per item (#908, #911).
- **2027-01-02**: Agent tool sandbox: an isolated harness and static checker in CI, with a sandbox-tested price-evidence tool that stays off by default (#914–#917).
- **2027-01-02**: Mission and ops crew reports now state sources, confidence and a next step, and crews stop re-sending work that failed its own checks (#900, #912, #921).
- **2027-01-02**: An Oracle runtime check is available to every agent at $0, with no model calls (#920).
- **2027-01-02**: Oracle job findings enter operational memory only after a six-rule accuracy filter (#903).

### Latest on GitHub

<!-- This section is regenerated daily by .github/workflows/update-readme.yml. Edits between the markers are overwritten. -->
<!-- AUTO:REPOS:START -->
**5** public repositories · **4** stars · Top languages: Python, TypeScript, Astro, HTML

| Repository | About | Language | Updated |
|---|---|---|---|
| [**ai-ops-atlas**](https://github.com/khaneilcampbell/ai-ops-atlas) ★1 | Atlas is a secure, observable AI operations control plane that unifies enterprise infrastructure, repositories, business workflows, and autonomous agents into one intelligent operating platform. | TypeScript | 2027-01-02 |
| [**benjaire.com**](https://github.com/khaneilcampbell/benjaire.com) ★1 | Independent project: static website for Benjaire, a New York company, deployed on GitHub Pages and Cloudflare `accessibility` `cloudflare-pages` `github-pages` `html-css` | Astro | 2027-01-01 |
| [**splunk-bruteforce-detection-lab**](https://github.com/khaneilcampbell/splunk-bruteforce-detection-lab) | Security operations lab simulating SMB brute-force attacks, with Splunk detection engineering and automated case triage in Python `blue-team` `cybersecurity` `detection-engineering` `python` | Python | 2026-12-21 |
| [**khaneilcampbell.com**](https://github.com/khaneilcampbell/khaneilcampbell.com) | AI-assisted portfolio site on GitHub Pages with Cloudflare DNS and automated security checks `accessibility` `cloudflare` `github-actions` `github-pages` | HTML | 2026-12-14 |
| [**multi-agent-commerce-pipeline**](https://github.com/khaneilcampbell/multi-agent-commerce-pipeline) ★2 | Multi-agent product pipeline: CrewAI agents on Claude, Canva MCP, and Shopify, deployed on a Linux VPS `ai-agents` `anthropic` `crewai` `mcp` | Python | 2026-11-11 |
<!-- AUTO:REPOS:END -->

### Tech stack

| Area | Tools |
|---|---|
| **AI and agents** | Claude, Claude Code, Anthropic API, OpenAI API, Gemini API (free tier), MCP servers and connectors, CrewAI, n8n, Ollama |
| **Languages** | Python, TypeScript, Rust (Tauri), PowerShell, SQL, Splunk SPL |
| **Frontend and testing** | React, Tauri, Playwright visual checks, Promptfoo evals, performance budgets, pdf.js |
| **Data and storage** | PostgreSQL (Supabase), Cloudflare D1 and R2 |
| **Cloud, CI/CD and infrastructure** | GitHub Actions, Cloudflare Workers, Pages and Access, Oracle Cloud Always Free, Terraform, Linux VPS with systemd, Docker, Git |
| **Security and observability** | Splunk Enterprise, Langfuse telemetry, CodeQL, gitleaks, pip-audit, Dependabot, CSP, MITRE ATT&CK, NIST incident response |
| **Enterprise IT** | ServiceNow, Confluence, Active Directory, Cisco Duo MFA, ITIL 4, Knowledge-Centered Service |

### Certifications

CompTIA Security+ · ITIL 4 Foundation · HDI KCS Foundation · HDI Customer Service Representative · AI Literacy: Advanced Course for Developers (Columbia University)
