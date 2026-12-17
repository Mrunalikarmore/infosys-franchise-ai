# FranchiseOps AI
### AI-Powered Franchise Operations & Intelligence Platform

**Program:** Infosys Springboard Virtual Internship 7.0 — Batch 4  
**Project:** FranchiseOps AI  
**Status:** all 4 milestone are completed
FranchiseOps AI is a centralized franchise operations platform designed to help manage outlet performance, workforce, inventory, marketing, customer sentiment and compliance activities. It combines role-based dashboards, structured business data, SQL-based analytics, operational AI agents and a Retrieval-Augmented Generation (RAG) knowledge assistant.

> This README consolidates the four milestone workstreams into one project-level overview. Milestone 4 items are described as implementation scope, not as completed achievements. Update counts, screenshots, team details and deployment results using evidence from the final repository.

---

## Contents
- [Problem Statement](#problem-statement)
- [Solution Overview](#solution-overview)
- [Key Features](#key-features)
- [Milestone-wise Development](#milestone-wise-development)
- [AI Copilot](#ai-copilot)
- [Operational Agents](#operational-agents)
- [Roles and Permissions](#roles-and-permissions)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Suggested Repository Structure](#suggested-repository-structure)
- [Run Instructions](#run-instructions)
- [Configuration and Security](#configuration-and-security)
- [Screenshots](#screenshots)
- [Testing and Evaluation](#testing-and-evaluation)
- [Project Status and Future Scope](#project-status-and-future-scope)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Problem Statement

Franchise businesses manage multiple outlets and operational areas. When outlet data, workforce information, stock levels, campaigns, customer feedback and audit records are handled in separate workflows, it becomes difficult to monitor performance, identify issues, enforce access permissions and obtain reliable business insights.

FranchiseOps AI aims to bring these workflows together in one application and provide data-grounded answers and operational support.

## Solution Overview

The application provides a unified interface where users can:
- Access pages and data according to their role.
- Monitor franchise and outlet-level operational information.
- Ask questions about live business data through a SQL-grounded Copilot.
- Ask domain and policy questions using a RAG knowledge base.
- Use operational agents to identify potential issues and generate findings or tickets.
- Improve Copilot coverage by teaching reviewed answers and adding knowledge sources.

The Copilot uses different answer paths depending on the question: SQL for live database values, RAG for retrieved reference material, and reviewed taught answers for recurring questions.

## Key Features

- Signup, login, JWT-based sessions and password recovery.
- Password validation and secure password hashing.
- Five roles with server-side Role-Based Access Control (RBAC).
- Admin dashboard and user management.
- Outlet-scoped access for applicable roles.
- Franchise analytics pages for workforce, outlets, inventory, marketing, sentiment and audit.
- SQL-based AI Copilot for structured business questions.
- RAG knowledge assistant using FAISS and BM25 retrieval.
- Source-referenced knowledge answers.
- Copilot teaching workflow for unanswered questions.
- Operational agents and agent simulator workflows.
- Docker packaging and hardware-aware runtime modes (Milestone 4 scope).

## Milestone-wise Development

### Milestone 1 — User Authentication Module
**Technologies:** Streamlit, JWT, Gmail OTP, ngrok, Google Colab.

The first milestone established the authentication foundation in a Streamlit application.

**Features covered:**
- Signup with username, email, password, confirmation password and security question.
- Login using username/email and password.
- JWT session token generation and session validation.
- Mandatory-field, email-format and password-strength validation.
- Forgot-password recovery using either a security question or email OTP.
- User dashboard with welcome information and logout.
- Separate Admin login and registered-user listing.
- Use of Google Colab Secrets for sensitive configuration and ngrok for exposing the notebook application when required.

**Outcome:** An authentication flow that became the foundation for integration into the main FranchiseOps application.

### Milestone 2 — Franchise Operations Application and RBAC
**Technologies:** Python, FastAPI, SQLite, JWT, PBKDF2/bcrypt, HTML, CSS, JavaScript, Google Colab.

This milestone integrated authentication into the FranchiseOps application and developed it into a multi-user platform.

**Features covered:**
- Integration of signup, login, forgot-password and reset-password flows into FastAPI.
- Password hashing and JWT bearer-token authentication.
- Generic login errors and account lockout after repeated incorrect attempts.
- Profile page with account details and supported profile updates.
- Five roles: Admin, Franchise Owner, Store Manager, Staff and Auditor.
- Server-side page and action authorization.
- Outlet-level data scoping for Store Manager and Staff where applicable.
- Admin dashboard for user management, role changes, account lock/unlock and activity history.
- SQL Copilot improvements with additional question patterns, query visibility and returned-row information.
- Responsive frontend improvements, loading/error feedback and dark-mode support.

**Core operational pages:**
- AI Copilot
- Workforce
- Outlets
- Inventory
- Marketing
- Sentiment
- Audit

**Important:** The Copilot at this stage is SQL-based. RAG and LLM-based knowledge retrieval are introduced in Milestone 3.

### Milestone 3 — RAG Knowledge Base, Copilot Improvement and Agent Simulators
**Technologies:** RAG, FAISS, BM25, embeddings, web crawling, PDF processing, Google Colab.

This milestone expanded the Copilot beyond structured database questions by adding a document and website knowledge base.

**Scope and features:**
- Build a RAG ingestion workflow to collect content from public websites and PDF documents.
- Extract and process document text and split it into chunks.
- Build FAISS and BM25 retrieval indexes.
- Connect the knowledge base to the FranchiseOps application.
- Generate knowledge-grounded answers with numbered references and a Sources section.
- Identify questions the Copilot cannot answer reliably and add reviewed answers through the Admin teaching workflow.
- Improve intents, synonyms and prompts where a knowledge-base answer is not appropriate.
- Improve simulators for the operational agents.
- Integrate earlier authentication, profile, RBAC, Admin dashboard and UI work into the application.
- Prepare the milestone presentation and live demonstration.

The milestone brief sets targets of **150+ website/PDF sources** and **50+ additional Copilot questions**. Replace these targets with the actual verified source count, chunk count and taught-question count from the running application.

**RAG answer flow:**
1. A user asks a knowledge-based question.
2. The system retrieves relevant content from the knowledge base.
3. Retrieved context is used to prepare an answer.
4. The response includes source references for verification.

### Milestone 4 — Docker, Copilot Question Feeding, Tuning and Final Integration
**Technologies:** Docker, Docker Compose, RAG, Qwen2.5, NLLB-200, CPU/GPU optimization.

Milestone 4 focuses on packaging the application, expanding Copilot coverage, improving answer quality and making the project easier to run across different hardware configurations.

**Implementation scope:**

**1. Dockerize the application**
- Create a Dockerfile and Docker Compose configuration.
- Add a separate GPU-enabled Compose configuration where supported.
- Configure application-data and model-cache volumes.
- Add an entrypoint that selects an appropriate AI execution mode.
- Keep secrets outside the container image and source repository.
- Verify application health, logs and startup behaviour.

**2. Hardware-aware AI modes**

| Mode | Intended environment | Behaviour |
|---|---|---|
| FULL | Higher-memory NVIDIA GPU | Run supported language and translation models using a configuration suitable for the available GPU. |
| LITE | Smaller GPU or suitable CPU | Use smaller or quantized model configurations to reduce memory requirements. |
| OFF | Low-resource machine | Disable local language/translation models while retaining SQL, RAG and taught-answer capabilities. |

The actual model configuration must be selected according to available hardware and verified through the application's System Check.

**3. Expand Copilot knowledge**
- Identify additional unanswered or weakly answered questions.
- Add reviewed answers and keywords through the Admin teaching workflow.
- Add relevant documents or websites to the RAG knowledge base.
- Improve SQL intents and synonyms for questions requiring live database values.
- Re-test questions after teaching and record results.

The milestone brief sets a target of **200+ additional questions** across franchise agreements, staffing and labour rules, food safety, customer service, inventory, marketing, audits, finance/GST, application KPIs and live-data comparisons. Record the actual completed count and topic distribution after verification.

**4. Evaluate and tune the Copilot**
- Measure the answer rate before tuning.
- Review weak matches and incorrect responses.
- Improve answers, keywords, retrieval sources, intents and synonyms.
- Check source quality, answer relevance and response formatting.
- Test typo handling, follow-up questions, charts and multilingual questions where configured.
- Compare Copilot behaviour across FULL, LITE and OFF modes.

**5. Final presentation and documentation**
- Prepare the final project presentation.
- Demonstrate the application, roles, agents, simulators and Copilot.
- Document setup, screenshots, evaluation results, limitations and future work.

**Current status:** Milestone 4 is in progress. Docker setup and the remaining tasks should be marked complete only after they have been run and verified in the target environment.

## AI Copilot

The Copilot combines three answer paths:

| Answer path | Used for | Grounding |
|---|---|---|
| SQL | Live outlet, workforce, inventory, campaign, sentiment and audit data | Application database |
| RAG | Explanations and domain questions from reference material | Retrieved document/website content |
| Taught answers | Recurring questions explicitly added through the teaching workflow | Reviewed question-answer entries |

Example question categories:
- Which outlet has the lowest customer satisfaction?
- How many staff members are assigned to a particular outlet?
- Which inventory items are below their reorder level?
- Which marketing campaign has the best ROI?
- Show negative customer reviews for a selected period.
- What does a franchise agreement say about renewal?
- What operational checks are relevant to food safety?

Live numerical answers should come from SQL. Knowledge answers should be grounded in retrieved sources. If the Copilot cannot support an answer, it should communicate that limitation rather than fabricate information.

## Operational Agents

The application includes six core operational agents documented in the Milestone 2 application:

| Agent | Responsibility |
|---|---|
| Workforce Agent | Workforce levels and attrition-related indicators |
| Outlets Agent | Outlet health scoring and outlet ranking |
| Inventory Agent | Stock coverage, low-stock detection and reorder tickets |
| Marketing Agent | Campaign performance and marketing insights |
| Sentiment Agent | Customer feedback and sentiment analysis |
| Audit Agent | Compliance checks and audit findings |

The agents run through background workflows and record operational findings. Later milestone work adds simulator workflows to test and improve agent behaviour. Document additional agents here only if they are present in the final integrated code.

## Roles and Permissions

| Role | Intended access |
|---|---|
| Admin | Full application access, agent execution and user/role management |
| Franchise Owner | Franchise-wide operational pages, Copilot and agent execution; no user administration |
| Store Manager | Copilot and selected operational pages scoped to their assigned outlet |
| Staff | Profile and permitted Copilot questions for their own outlet |
| Auditor | Read-only access to operational information; cannot execute agents or modify records |

Permissions are enforced on the server, not only by hiding frontend menu items. Store Manager and Staff data access is scoped to the assigned outlet where applicable.

## Architecture

```mermaid
flowchart TD
    U[Users] --> UI[Web Frontend]
    UI --> API[FastAPI Application]
    API --> AUTH[Authentication and JWT]
    API --> RBAC[Role-Based Access Control]
    API --> DB[(SQLite Database)]

    API --> COP[AI Copilot]
    COP --> SQL[SQL Query Layer]
    COP --> RAG[RAG Retrieval]
    COP --> TEACH[Taught Answers]

    SQL --> DB
    RAG --> FAISS[FAISS Index]
    RAG --> BM25[BM25 Index]
    FAISS --> KB[Knowledge Base]
    BM25 --> KB

    API --> AG[Operational Agents]
    AG --> WF[Workforce]
    AG --> OUT[Outlets]
    AG --> INV[Inventory]
    AG --> MKT[Marketing]
    AG --> SEN[Sentiment]
    AG --> AUD[Audit]

    API --> DOCKER[Docker Deployment]
```

This is a high-level view of the system. Refer to the current source code for exact module boundaries and runtime wiring.

## Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Backend and APIs | FastAPI, Uvicorn |
| Initial authentication prototype | Streamlit |
| Database | SQLite |
| Authentication/security | JWT, PBKDF2/bcrypt password hashing, RBAC |
| Frontend | HTML, CSS, JavaScript |
| Data processing | Pandas, NumPy, SciPy |
| Machine learning/sentiment | Scikit-learn, VADER Sentiment |
| Agent orchestration | LangGraph |
| RAG | FAISS, BM25, embeddings, document chunking |
| Language model | Qwen2.5 (runtime configuration dependent) |
| Translation | NLLB-200 (where enabled) |
| Documents | PDFPlumber, ReportLab |
| Visualization | ECharts, Matplotlib |
| Development | Google Colab, ngrok |
| Deployment | Docker, Docker Compose |

Record exact installed package versions in `requirements.txt` from the tested environment. Optional GPU/CPU packages depend on the selected deployment mode.

## Suggested Repository Structure

The following is an illustrative layout. Adjust names to match the actual repository and keep only files that exist.

```text
FranchiseOps-AI/
├── README.md
├── requirements.txt
├── Milestone1/
│   ├── README.md
│   ├── authentication_notebook.ipynb
│   └── screenshots/
├── Milestone2/
│   ├── README.md
│   ├── FranchiseOps_Milestone2_Integrated.ipynb
│   └── screenshots/
├── Milestone3/
│   ├── README.md
│   ├── FranchiseOpsAI_RAG_Builder_FINAL.ipynb
│   ├── FranchiseOps_AI_v5.ipynb
│   ├── taught_questions.csv
│   ├── presentation/
│   └── screenshots/
└── Milestone4/
    ├── README.md
    ├── Dockerfile
    ├── docker-compose.yml
    ├── docker-compose.gpu.yml
    ├── entrypoint.sh
    ├── .env.example
    ├── requirements.txt
    ├── taught_questions.csv
    ├── presentation/
    └── screenshots/
```

## Run Instructions

The project has been developed through milestone-specific Google Colab notebooks. The final Docker workflow is part of Milestone 4 and should be used once its configuration is complete and verified.

### Google Colab

1. Open the relevant milestone notebook in Google Colab.
2. Select the required runtime (GPU where required by the notebook/model).
3. Add required secrets through the Colab Secrets panel and grant notebook access.
4. Run the notebook using **Runtime → Run all**.
5. Open the application URL printed by the final cell. Configure ngrok only if the Colab proxy requires it.

Use the integrated application notebook for the milestone version you want to demonstrate. Notebook filenames may differ between milestone folders.

### Docker (Milestone 4 workflow)

These are the intended commands once the Dockerfile, Compose files, environment configuration and dependencies have been completed:

```bash
# Build and start
docker compose up --build

# Start in background
docker compose up -d --build

# Check containers
docker compose ps

# Follow logs
docker compose logs -f

# Stop containers (named volumes are retained)
docker compose down
```

For a GPU-enabled setup, after configuring NVIDIA container support:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build
```

Open the application at `http://localhost:8000` if the configured server exposes port 8000. Verify the health endpoint and Admin → System Check, where available. Do not consider Docker deployment complete until the application has been tested in the intended FULL, LITE and OFF configurations.

## Configuration and Security

Depending on the milestone and execution environment, configuration may include:

| Variable / Secret | Purpose |
|---|---|
| `JWT_SECRET` | Signs authentication tokens |
| `NGROK_AUTHTOKEN` | Optional public tunnel for Colab |
| `EMAIL_ADDRESS` | Sender address for OTP email |
| `EMAIL_PASSWORD` | Gmail App Password for OTP delivery |
| `ADMIN_EMAIL_ID` | Optional Admin account configuration |
| `ADMIN_PASSWORD` | Optional Admin account configuration |
| Hugging Face token | Model access where required |

Use Colab Secrets for notebook execution or a local `.env` file for Docker. Keep `.env` out of Git and commit only a sanitized `.env.example` with placeholder values.

**Never commit real passwords, API keys, tokens, OTPs, private user data or local database files.**

## Screenshots

Add screenshots from the actual running application and replace these suggested paths with real filenames:

| Screenshot | Demonstrates |
|---|---|
| `screenshots/authentication/login.png` | Login page |
| `screenshots/authentication/signup.png` | Signup and validation |
| `screenshots/authentication/forgot-password.png` | Password recovery |
| `screenshots/dashboard/home.png` | Main dashboard |
| `screenshots/dashboard/admin.png` | Admin dashboard and user management |
| `screenshots/agents/workforce.png` | Workforce agent |
| `screenshots/agents/outlets.png` | Outlet health and ranking |
| `screenshots/agents/inventory.png` | Inventory monitoring |
| `screenshots/agents/marketing.png` | Marketing insights |
| `screenshots/agents/sentiment.png` | Customer sentiment |
| `screenshots/agents/audit.png` | Audit findings |
| `screenshots/copilot/sql-answer.png` | SQL-grounded answer |
| `screenshots/copilot/rag-sources.png` | RAG answer with source references |
| `screenshots/copilot/teach-copilot.png` | Copilot teaching workflow |
| `screenshots/deployment/system-check.png` | Runtime and system check |
| `screenshots/deployment/docker.png` | Docker containers running |

## Testing and Evaluation

**Application and security**
- Signup, login, logout and password recovery.
- Password hashing and JWT validation.
- Account lock behaviour.
- Role-specific page and action permissions.
- Outlet-level access restrictions.
- Admin user-management protections.

**Copilot**
- Exact SQL questions return values from the database.
- Unsupported questions do not produce fabricated figures.
- RAG answers are relevant to retrieved content and show sources.
- Taught questions return the reviewed answer.
- Typo handling, follow-up questions and multilingual behaviour are tested where enabled.

**Milestone 4 measurements — fill with verified results**

| Metric | Result |
|---|---|
| Indexed sources | Add measured count |
| Document chunks | Add measured count |
| Taught questions | Add measured count |
| Copilot answer rate before tuning | Add measured result |
| Copilot answer rate after tuning | Add measured result |
| FULL mode load time / memory / response time | Add measured result |
| LITE mode load time / memory / response time | Add measured result |
| OFF mode response time | Add measured result |

Use measured results from the running application. Do not present target values as achieved results.

## Project Status and Future Scope

**Completed**
- [x] Milestone 1 — Authentication module.
- [x] Milestone 2 — Franchise operations application, authentication integration and RBAC.
- [x] Milestone 3 — RAG knowledge base, Copilot improvements and agent simulator work.

**In progress**
- [ ] Milestone 4 — Docker packaging and runtime modes.
- [ ] Expand Copilot teaching dataset to the milestone target and verify the final count.
- [ ] Evaluate and tune Copilot responses across supported runtime modes.
- [ ] Complete final presentation, screenshots and integrated documentation.

**Potential future enhancements**
- Connect verified live data sources instead of relying only on generated or seeded data.
- Improve retrieval through metadata filtering, chunking strategies and reranking.
- Add evaluation datasets for SQL, RAG and agent workflows.
- Improve observability, auditability and agent approval workflows.
- Explore scalable deployment and monitoring.

## Team and Acknowledgements

Developed as part of the **Infosys Springboard Virtual Internship 7.0 — Batch 4**.

We sincerely thank **Infosys Springboard** for providing the opportunity to learn, collaborate and work on a practical AI-powered application. We also thank our Batch 4 mentor for the guidance, feedback and support throughout the milestones, and our teammates for their collaboration and contributions.
 I have assigned different team member for each milestone

**Mentor:** MOHAMEDSIPLI M


## License

Add the license selected for this repository. If no license file is present, the project has no explicit open-source reuse license.
