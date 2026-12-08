# Hi, I'm Robert (Bob) Son 👋

**Prompt Engineer / AI Engineer · AI Business Analyst · Scrum Master** — I bridge process engineering, agile delivery, and applied AI/ML.

Currently a Product Owner at **Gateway AI Advisory**, where I own backlog priorities, acceptance criteria, and deliverable quality across 9 concurrent client AI workflow automation engagements. 8+ years across federal DoD and commercial environments as a Scrum Master, Process Analyst, and Technical Project Manager.

- 🎖️ U.S. Army Veteran · Active DoD Secret Clearance (TS/SCI Eligible)
- 📜 CSM · CSPO · AI-Empowered SAFe Agilist · Lean Six Sigma Yellow Belt
- 🔐 Hands-on IAM/security governance — RBAC design, joiner-mover-leaver
- 📍 Richmond, VA — open to remote, North Carolina, Puerto Rico, Florida, Texas, New Mexico.
- 🔗 [LinkedIn](https://www.linkedin.com/in/robert-son-0b33b3bb)

---

## What I Build

I pair process engineering fundamentals (BPMN, workflow redesign, RACI) with hands-on AI/ML development — from automation scenarios to full RAG pipelines.

| Project | What it does |
|---|---|
| 🔐 [**IAM-Access-Governance-Lab**](https://github.com/robertciceroson/IAM-Access-Governance-Lab) | Self-contained Keycloak IAM lab — **RBAC as code**, automated **joiner-mover-leaver** lifecycle scripts, and an **audit-readiness report** (Markdown + CSV export) — built and verified end-to-end against a live Keycloak deployment. |
| 📊 [**Process-Engineering-Portfolio**](https://github.com/robertciceroson/process-engineering-portfolio) | 19 published BPMN swimlane/flowchart/VSM diagrams from federal DoD and commercial engagements (Army CID, Pentagon agencies, client process redesigns). |
| 💳 [**Interpretable-Credit-Risk-Model**](https://github.com/robertciceroson/interpretable-credit-risk-model) | Credit scoring pipeline deliberately stress-tested — planted data-leakage feature caught pre-deployment (0.99→0.68 AUC after removal), fairness audit surfacing a 3.7x disparate impact via an unused proxy feature, SHAP/Kernel SHAP/LIME implemented from scratch with verified additivity. |
| 📊 [**Weekly-Leadership-Digest-Automation**](https://github.com/robertciceroson/weekly-leadership-digest-automation) | Make.com multi-source automation — Notion + Slack + Calendar → Gemini AI synthesis → HTML executive digest. Replaces 3 hrs/week of manual Monday reporting. [Blueprint](https://github.com/robertciceroson/weekly-leadership-digest-automation/blob/main/Executive-Report-Automation-Updated.json) · [VSM](https://github.com/robertciceroson/process-engineering-portfolio/blob/main/executive-report-automation-vsm.pdf) · [Live demo](https://robertciceroson.github.io/process-engineering-portfolio/executive-dashboard/) |
| 💰 [**AI-Workflow-ROI-Analysis**](https://github.com/robertciceroson/AI-workflow-ROI-analysis) | Cost-benefit analysis and ROI model for AI workflow automation — Excel-based CBA calculator with before/after metrics, payback period, and 3-year ROI projection. [Live demo](https://docs.google.com/spreadsheets/d/1EVz2vaeOSHu5mjn9EpmmQTRi55DBbRtIgxBc3a2PN_I/edit?gid=2133443925#gid=2133443925) |
| 🤖 [**HR-Policy-QA-Bot**](https://github.com/robertciceroson/HR-Policy-QA-Bot) | RAG-powered HR policy chatbot — LangChain, FAISS, FastEmbed, and Groq (gpt-oss-120b), served via Streamlit. Grounded, source-cited answers; honest fallback when it doesn't know. [Live demo](https://hr-policy-app-bot-mfgzhuyzqgkkdglxg4mnj2.streamlit.app) |
| ✅ [**HR-Policy-eval-harness**](https://github.com/robertciceroson/hr-policy-eval-harness) | 73-item hand-curated golden dataset + evaluation harness for the HR Policy QA Bot — 87.7% overall as published (83.6% under honest cross-validated calibration; 100% on adversarial/ambiguity handling). Includes a [Pilot Playbook](https://github.com/robertciceroson/hr-policy-eval-harness/blob/main/PILOT_PLAYBOOK_HR_Policy_QA_Bot.md) applying PM methodology (success criteria → validation → root-cause analysis → transition/adoption plan) to turn results into a concrete engineering recommendation. |
| 📈 [**HR-RAG-Architecture-Benchmark**](https://github.com/robertciceroson/hr-rag-architecture-benchmark) | Controlled benchmark of 12 RAG architectures (TF-IDF, BM25, dense, hybrid, chunking strategies, cross-encoder reranking, HyDE, LLM scope gating) on the HR Policy golden dataset, with cross-validated calibration and McNemar significance tests. **Reranker + LLM scope gate raised accuracy from 83.6% to 98.6% and out-of-scope detection from 30% to 100% (p = 0.003)**; documents where popular techniques hurt and where results are statistically tied. CI-tested (17 tests). | |
| 🏠 [**Airbnb-Price-Prediction**](https://github.com/robertciceroson/Airbnb-Price-Prediction) | NYC Airbnb price prediction — end-to-end ML pipeline (XGBoost/Random Forest + EDA + interactive prediction interface, ~49K listings). [Live demo](https://airbnb-price-prediction-by5k7fkxjazxt2vsddtss5.streamlit.app) |
| 🏙️ [**Airbnb-AI-Service**](https://github.com/robertciceroson/airbnb-ai-service) | FastAPI REST API + LangGraph multi-tool agent + BM25 RAG — NYC price prediction + AI-powered Airbnb customer support chatbot (policy search, refund guidance, dispute escalation).  **Independently deployed to Azure Container Apps via automated GitHub Actions CI/CD (build → push to ACR → deploy) — live and continuously running, on top of Render + Streamlit Cloud.** [Live demo](https://airbnb-ai-service-tubhzkkmermmacr29pmakg.streamlit.app) |
| ✅ [**Airbnb-support-chat-eval-harness**](https://github.com/robertciceroson/airbnb-support-chat-eval-harness) | 77-item hand-curated golden dataset + evaluation harness for the Airbnb AI Service Support Chat (3-tool LangGraph agent) — 80.5% overall (100% on adversarial, escalation, and ambiguity handling). Surfaced a real data-quality finding: 6 of 16 knowledge-base documents were mis-scraped or off-topic. Includes [Pilot Playbook](https://github.com/robertciceroson/airbnb-support-chat-eval-harness/blob/main/PILOT_PLAYBOOK_Airbnb_Support_Chat.md) applying the same PM methodology (success criteria → validation → root-cause analysis → transition/adoption plan) to a harder multi-tool evaluation problem. |
| ❤️ [**Heart-Disease-Risk-Prediction**](https://github.com/robertciceroson/Heart-Disease-Risk-Prediction) | Binary classification pipeline — XGBoost/LightGBM, ~0.92+ ROC-AUC (Cleveland Heart Disease dataset, 303 patients). [Live demo](https://heart-disease-risk-prediction-mk88qyzt4gvsggj3t3czwd.streamlit.app) |
| 🔢 [**Digit-Recognition-App**](https://github.com/robertciceroson/Digit-Recognition-App) | CNN-based digit recognition — NumPy MLP from scratch + PyTorch MLP/CNN, ~98–99% accuracy on MNIST + interactive drawing widget. [Live demo](https://digit-recognition-app-hpkvnqs8qn94rjwd4ydziz.streamlit.app) |
| 🎬 [**NLP-Movie-Review-Sentiment-Classifier**](https://github.com/robertciceroson/NLP-Movie-Review-Sentiment-Classifier) | Full NLP pipeline — TF-IDF/Word2Vec/GloVe + fine-tuned DistilBERT, ~91% accuracy, 0.97 ROC-AUC (IMDB dataset). [Live demo](https://nlp-movie-review-sentiment-classifier-gf8ognas6stctqqixdyq5r.streamlit.app) |
| 🧪 [**Selenium-Eligibility-Automation**](https://github.com/robertciceroson/selenium-eligibility-automation) | 41-case data-driven test suite — Selenium WebDriver + GitHub Actions CI/CD; automated eligibility validation across multiple test scenarios. |
| 📊 [**Executive Weekly Briefing Dashboard**](https://robertciceroson.github.io/process-engineering-portfolio/executive-dashboard/) | Interactive HTML executive dashboard — filter bar, badge filtering, collapsible sections, live item count. [Live demo](https://robertciceroson.github.io/process-engineering-portfolio/executive-dashboard/) |

---

## Background

- 🛡️ **AI Control Tester**, Ascendion (Contract) supporting Capital One — Operational Risk Management (ORM) and AML control testing; GenAI-assisted testing automation and AI output validation with audit-ready documentation
- 🤖 **Prompt Engineer / AI Engineer & AI Business Analyst**, Gateway AI Advisory — 9 concurrent client AI workflow automation engagements; RAG pipelines, CBA/ROI reporting, requirements elicitation
- 🪖 **Project Manager (Acting Program Manager)**, Zantech IT Services — Army CID modernization (ALERTS, DRS, ACIS & Helpdesk); supported 10,000–15,000 global users
- 🔍 **Business Process Engineer (Surge Support)**, Skybridge Aviation — Stakeholder interviews across 17 departments; AS-IS process engineering package (BPMN diagrams + SOPs) delivered as primary engagement deliverable
- 📋 **Management Analyst**, Copper River Technologies — Validated 50+ enterprise business process deliverables against traceability matrices; BPMN process diagrams for Pentagon/OUSD and WHS engagements
- 🏛️ **Business Requirements Analyst**, Protek Consulting — Fourth Estate Manpower Tracking System (FMTS) modernization
- 🧪 **IT Quality Assurance Analyst**, Deloitte — Selenium/JavaScript test automation
- 🎖️ **Recovery Care Coordinator**, T.A. Consulting/GDIT — USMC Wounded Warrior program, 30+ concurrent cases
- 🎓 M.A. Cross-Cultural Communication & International Relations, Newcastle University
- 🎓 B.S. Economics, VCU

---

📫 Reach me on [LinkedIn](https://www.linkedin.com/in/robert-son-0b33b3bb)
