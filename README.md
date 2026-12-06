<p align="center">
  <img src="assets/rexora-logo.png" alt="Rexora Hire" width="250">
</p>

<h1 align="center">Rexora Hire</h1>

<p align="center"><strong>Hire smarter. Work less.</strong></p>

<p align="center">
  Rexora's AI-powered recruitment workspace for small and midsize hiring teams.<br>
  <strong>v1.0.0-beta.1</strong> · Local beta candidate
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-2563EB?style=flat-square">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-2563EB?style=flat-square">
  <img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-2563EB?style=flat-square">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-2563EB?style=flat-square">
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-2563EB?style=flat-square">
</p>

[![Rexora Hire Overview with recruiting metrics and a stage distribution chart](assets/screenshots/overview.png)](assets/screenshots/overview.png)

## What Rexora Hire solves

When applications, interview notes, offers, and spreadsheets sit in different places, recruiters spend time reconciling status and managers have to reconstruct the numbers for every hiring review. Rexora Hire brings those records into one workspace so teams can see what needs attention, understand how candidates move through the pipeline, and generate reports from the same underlying data.

## Product capabilities

| Area | What teams can do |
| --- | --- |
| Recruitment operations | Manage candidates, jobs, applications, interviews, and offers. Use list or Kanban views, follow stage history, and record confirmed start dates. |
| Recruiting analytics | Filter by time period, job, department, or source. Review stage conversion, time to hire, and offer outcomes. Export aggregate results to CSV. |
| Rexora Intelligence | Ask natural-language questions about recruiting metrics. Review the tools used, data sources, reporting window, and structured answer. |
| Data import | Map CSV and XLSX fields, preview validation results, and confirm imports. Review text extracted locally from PDF resumes before creating candidate records. |
| Reports and automation | Generate versioned reports and export PDF, XLSX, or CSV. Set up recurring reports and recruiting reminders, or run a rule manually and inspect its history. |
| Workspace administration | Manage memberships and invitations with Owner, Admin, Recruiter, and Viewer roles. Review account sessions and audit events. The interface supports English and Simplified Chinese. |

## Product tour

These screenshots were captured in Microsoft Edge from the running application with an isolated database and fictional records. The intelligence screenshot shows Mock Mode.

| Candidates | Pipeline Kanban |
| --- | --- |
| [![Candidate directory with fictional profiles](assets/screenshots/candidates.png)](assets/screenshots/candidates.png) | [![Application cards grouped by recruiting stage](assets/screenshots/pipeline-kanban.png)](assets/screenshots/pipeline-kanban.png) |
| **Analytics** | **Rexora Intelligence** |
| [![Analytics filters, metrics, and recruiting charts](assets/screenshots/analytics.png)](assets/screenshots/analytics.png) | [![Mock recruiting answer with a read-only tool trace](assets/screenshots/rexora-intelligence.png)](assets/screenshots/rexora-intelligence.png) |
| **Data Import** | **Reports** |
| [![CSV mapping and validation preview before import](assets/screenshots/data-import.png)](assets/screenshots/data-import.png) | [![Generated recruitment report with export options](assets/screenshots/reports.png)](assets/screenshots/reports.png) |
| **Automation** | **Team Management** |
| [![Automation rules with manual execution and controls](assets/screenshots/automation.png)](assets/screenshots/automation.png) | [![Workspace membership and role assignments](assets/screenshots/team-management.png)](assets/screenshots/team-management.png) |

### Mobile interface

<a href="assets/screenshots/mobile-interface.png"><img src="assets/screenshots/mobile-interface.png" alt="Rexora Hire Overview at a 390-pixel mobile viewport" width="350"></a>

## Technical architecture

```mermaid
flowchart TD
    Browser["Web workspace<br/>HTML, CSS, JavaScript"] -->|REST API| API["FastAPI application"]
    API --> Access["Session and workspace checks<br/>Role-based access control"]
    Access --> Identity[("Central SQLite<br/>Identity, memberships, audit")]
    Access --> Workflow["Recruiting, analytics, imports,<br/>reports, and automation"]
    Workflow -->|SQLAlchemy| Tenant[("Workspace-specific SQLite<br/>Recruiting records and reports")]
    Access --> Intelligence["Rexora Intelligence<br/>Validated function calling"]
    Intelligence --> Tools["Read-only reporting tools"]
    Tools -->|Mock mode: authorized data| Tenant
    Alembic["Alembic migrations"] --> Identity
    Alembic --> Tenant

    classDef app fill:#eff6ff,stroke:#2563eb,color:#111827;
    classDef data fill:#f8fafc,stroke:#64748b,color:#111827;
    class Browser,API,Access,Workflow,Intelligence,Tools app;
    class Identity,Tenant,Alembic data;
```

The central registry owns identity, workspace memberships, and audit records. Each workspace has a separate SQLite business database. The API resolves the authorized workspace from the session, checks the role for the operation, and then selects the workspace database. Stage changes and related business writes use transactions to preserve workflow history. The SQLite deployment design uses a single application instance.

### AI Agent and function calling

1. A question enters the agent with an authorized workspace and approved reporting filters.
2. The agent selects a predefined analytics tool. The server validates tool arguments and preserves the approved reporting scope.
3. Read-only tools return scoped aggregates. The answer includes a tool trace and the data sources used for its figures.
4. Mock Mode uses deterministic processing and local data. The provider integration was exercised with simulated HTTP. Live validation remains pending and is restricted to an isolated synthetic dataset.

The agent supports human decision-making. Hiring, rejection, and other workflow decisions remain with authorized users.

## Technology stack

| Layer | Technologies and responsibilities |
| --- | --- |
| Application | Python, FastAPI, Pydantic, REST API, HTML, CSS, and JavaScript |
| Storage | SQLAlchemy 2.x, SQLite, and Alembic migrations |
| Intelligence | AI Agent orchestration, schema-validated Function Calling, and read-only analytics tools |
| Access | Server-side sessions, RBAC, and workspace-level multi-tenancy |
| Verification | pytest backend and database tests, Microsoft Edge Playwright, and offline AI evaluation |
| Release engineering | Docker packaging and GitHub Actions workflow prepared in the private source project |

## Development results

| Validation | Result |
| --- | --- |
| Backend and database | **207 passed**, 1 skipped because Docker was unavailable |
| Real-browser regression | **49 passed** in Microsoft Edge with Playwright |
| Offline AI evaluation | **88 passed**, including 44 Mock and 44 simulated HTTP cases |
| Development history | **13 completed development phases** recorded in the private source repository |

This is a local beta candidate. Real AI model calls, Docker runtime validation, and internet deployment have yet to be completed. The screenshots and metrics illustrate a fictional workspace.

## Roadmap

- Validate Docker startup, restart persistence, HTTPS proxying, and supported browser targets in an isolated environment.
- Validate live model behavior on synthetic inputs under an approved budget.
- Verify production email delivery, backup recovery, and operational monitoring in the target environment.
- Run a controlled beta with hiring teams and use their feedback to prioritize changes.

This public repository presents product documentation and screenshots. The application source is maintained in a separate private repository.
