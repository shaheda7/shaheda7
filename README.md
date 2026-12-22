<div align="center">

# Shaheda Basha

### AI & Data Platforms · Cloud Architecture · Agentic Systems

Designing the platforms, patterns, and guardrails that turn AI and data ideas into practical systems.

[![GitHub](https://img.shields.io/badge/GitHub-shaheda7-181717?style=for-the-badge&logo=github)](https://github.com/shaheda7)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/shaheda-basha/)

**[What I build](#what-i-build)** · **[Explore projects](#project-dashboard)** · **[Monthly project log](#monthly-project-log)**

</div>

---

## What I build

- **AI agents & workflows:** Creating agents for business analysis and solution design tasks, and exploring scenario simulation through a [Microsoft 365 Copilot agent proof of concept](https://github.com/shaheda7/twin-life-enterprise).
- **Data platforms:** Working with Azure Data Factory (ADF), SQL, NoSQL, and Azure Cosmos DB across data and cloud architecture.
- **Power Platform:** Working with Microsoft Power Platform to support business and solution needs.
- **Cloud & platform engineering:** Working across Azure, AWS, Kubernetes, infrastructure as code, and CI/CD to support cloud-native systems.
- **Architecture & governance:** Documenting design trade-offs and security decisions, including [architecture decision records](https://github.com/shaheda7/docs-adr).

## Project dashboard

### 🤖 [Twin Life Enterprise](https://github.com/shaheda7/twin-life-enterprise)
**Agentic AI · Microsoft 365 Copilot · Proof of concept**

A declarative agent proof of concept for scenario simulation and architecture comparison, with a sample simulation microservice and demo materials.

#### Architecture at a glance

```mermaid
flowchart TB
    U["User<br/>Scenario and comparison request"]

    subgraph A["Agent environment · intended integration"]
        C["Copilot Chat / Agents Playground"]
        M["Declarative agent configuration<br/>Intents and connector"]
        C -.-> M
    end

    subgraph S["Local Node.js service · implemented"]
        API["Simulation API<br/>POST /simulate · POST /compare<br/>GET /results/:id"]
        KPI["Mock KPI calculations<br/>Cost · risk · time to market"]
        MEM[("In-memory results")]
        API --> KPI
        KPI --> MEM
        MEM --> API
    end

    CLI["Developer / curl"]
    G["Grounding sources<br/>SharePoint · Foundry · Fabric<br/>Configuration required"]

    U -.->|"Prompt"| C
    M -.->|"Intended HTTP connector"| API
    API -.->|"Intended results"| M
    M -.->|"Intended summary"| U
    CLI -->|"Local HTTP request"| API
    G -.->|"Planned grounding"| M
```

Solid arrows show service-side flow or local testing; dashed arrows show the intended agent and grounding integrations. The diagram shows logical boundaries, **not an established secure deployment**. The service uses HTTP; bearer authentication is optional and excludes `/health`. HTTPS is described in the project documentation but is not enabled by the current service entry point. Results are illustrative and stored in memory.

[Explore the service](https://github.com/shaheda7/twin-life-enterprise/tree/HEAD/microservice) · [Agent configuration](https://github.com/shaheda7/twin-life-enterprise/blob/HEAD/agent.yaml) · [Demo flow](https://github.com/shaheda7/twin-life-enterprise/blob/HEAD/DEMO_SCRIPT.md)

### 🧭 [AI Architect Roadmap](https://github.com/shaheda7/ai-architect-roadmap)
**AI architecture · Learning tracker · Agent exploration**

A collection of AI architecture learning materials, including a tracker, notes, and directories for deep-research and multi-agent work.

### 🏗️ [Architecture Decision Records](https://github.com/shaheda7/docs-adr)
**Architecture as documentation · Decisions · Trade-offs**

An architecture decision record repository, including a record on selecting a secrets manager.

### ☁️ [Solutions Architecture Portfolio](https://github.com/shaheda7/shaheda-basha)
**Cloud architecture · Java · DevOps · GenAI**

A portfolio overview spanning cloud architecture, data systems, microservices, infrastructure as code, and AI-driven automation.

## Architecture approach

```text
  BUSINESS NEED        DESIGN             BUILD & OPERATE         LEARN
  ─────────────   →   ─────────────   →   ─────────────────   →   ─────────────
  Context & goals     Architecture        Platform & automation    Feedback
  Constraints         Decisions           Security & reliability   Iteration
```

I use architecture to connect the **why** behind a solution to its **components, trade-offs, and operational needs**.

## Monthly project log

Selected repository activity across AI, data platforms, and architecture. Dates indicate activity, not necessarily project completion.

| Month | Project | Focus | Evidence |
|:--|:--|:--|:--|
| Dec 2026 | [AI & Data Profile Dashboard](https://github.com/shaheda7/shaheda7) | Created a GitHub profile dashboard to bring together AI, data, and architecture work. | [Dashboard](https://github.com/shaheda7/shaheda7#readme) |
| Sep 2026 | [AI in Actions](https://github.com/shaheda7/skills-ai-in-actions) | GitHub Skills exercise: added an AI inference workflow and refined its prompt and response display. | [Workflow commit](https://github.com/shaheda7/skills-ai-in-actions/commit/0b4b975c7e899f6ee8b028e7a4f9afa3781ab28e) |
| Sep 2026 | [Hello GitHub Actions](https://github.com/shaheda7/skills-hello-github-actions) | GitHub Skills exercise: added a workflow to post a welcome comment on pull requests. | [Workflow commit](https://github.com/shaheda7/skills-hello-github-actions/commit/755b2880af0fe63fd8085b6f5e4b7d1f939c3d1f) |
| Jul 2026 | [Twin Life Enterprise](https://github.com/shaheda7/twin-life-enterprise) | Updated the next steps for a Copilot agent and architecture-simulation proof of concept. | [README update](https://github.com/shaheda7/twin-life-enterprise/commit/d0b1a442785344d83baa987534443d03ab830520) |

<details>
<summary><b>Monthly entry template</b></summary>

```markdown
| YYYY-MM | [Project name](project-url) | Problem, approach, and key learning | [Code / diagram](evidence-url) |
```

For LinkedIn, use the project link and describe the **problem**, **architecture**, **your contribution**, and any **verified results**.

</details>

## Curated learning

Selected forked resources for continued exploration; these are **upstream projects**, not claims of original authorship:

- [Platform Skills](https://github.com/shaheda7/platform-skills) — platform engineering and cloud-native practices.
- [Multi-Agent Reference Architecture](https://github.com/shaheda7/multi-agent-reference-architecture) — patterns for enterprise multi-agent systems.
- [Agent Governance Toolkit](https://github.com/shaheda7/agent-governance-toolkit) — governance and reliability for AI agents.

---

<div align="center">

**Building thoughtfully. Designing for change. Learning in public.**

[Connect on LinkedIn](https://www.linkedin.com/in/shaheda-basha/) · [Browse all repositories](https://github.com/shaheda7?tab=repositories)

</div>
