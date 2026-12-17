# FranchiseOps AI - Milestone 3

One integrated notebook: the final app (agents, Copilot, RAG, simulators) with the Milestone 2 work (Profile, RBAC, Admin dashboard) merged in.

## How to run
1. Open `Milestone3_FranchiseOps_Integrated.ipynb` in Colab and set **Runtime -> T4 GPU**.
2. **Part A (RAG Builder, runs first):** crawls 185 seed websites (franchise operations, labour rules, FSSAI / HACCP, supply chain, GST), downloads every PDF it finds to `MyDrive/FranchiseOps_AI/rag_pdfs/`, chunks the text, builds FAISS + BM25 and writes `synthetic_kb/all_chunks.jsonl`. Cell A14 prints the source report (`rag_report.json`).
3. **Part B (the app):** run the remaining cells and open the printed link. **Admin -> System check** shows the chunks loaded from Drive.
4. Admin login (demo mode): `admin@infosys.com` / `Admin@123`. Set Colab Secrets `ADMIN_EMAIL_ID` / `ADMIN_PASSWORD` to use your own. No keys, tokens or `.db` files are in this repo.
5. Admin -> Copilot -> Teach -> import `taught_questions.csv` (57 questions).

## Roles
Admin, Franchise Owner, Store Manager (one outlet), Staff (one outlet), Auditor (read-only), Customer. The server checks the role on every request; a refused action returns **403 Forbidden**. The last active Admin cannot be demoted, locked or deleted.

## Why the final app's login was kept
HttpOnly JWT cookie, PBKDF2 hashing, progressive lockout, OTP and session revocation, and it is already wired to approvals, four-eyes, audit log and outlet scope. Added from Milestones 1 and 2: the strong e-mail / password rules, Auditor role, delete / lock / unlock, activity log, light theme with dark mode. All times are IST.

## How the Copilot answers
Order of layers: taught answers -> small talk, typo fix, follow-ups -> **exact SQL** (INTENTS: pattern / title / SQL in `copilot_pro.py`, synonyms in `qa.py`; the SQL is shown with each answer) -> agents -> **RAG** (BM25 + FAISS vectors + reranker, with citations) -> Qwen LLM. Every number comes from SQL. If nothing matches it says it does not know.

## Simulator improvements (`sim_plus.py`, shown under each simulator page)
All simulators have a random **seed**, a list of **assumptions**, **10th-90th percentile** ranges, read their starting values from the database and never write to it.
- **Inventory:** seasonality, random supplier delay, stock-out probability, service level, 3 reorder rules compared.
- **Workforce:** attrition by tenure band, hiring lead time, overtime vs hiring-pipeline cost.
- **P&L:** price elasticity, wage and rent inflation, best and worst price band.
- **Marketing:** diminishing returns, campaign fatigue, ROI by channel with a range.
- **Sentiment:** effect of fixing the top complaint on CSAT and repeat visits.
- **Audit:** chance of failing the next audit from open findings and days to compliance.

## To fill in after running on Colab (needs your Colab / Drive)
- RAG sources and chunks collected (target 150+): copy from the A14 report: websites ___, PDFs ___, chunks ___
- Taught questions counter: 57 imported (target 50+)
- Answer rate before / after: Admin -> Copilot insights: _____
- Screenshots (before / after simulators, 403 refusal, light and dark theme): add to `screenshots/`
