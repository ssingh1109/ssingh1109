<div align="center">

# Hey, I'm Siddhant Singh! 👋

### Full-Stack Developer · Python Analytics Engineer · Recovering Notebook Refactorer

**Building production Nordic ERP systems by day, star-schema dashboards & zero-key RAG platforms by night, and automating away every boring chore with Claude Code.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-siddhantsingh603-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/siddhantsingh603/)
[![Email](https://img.shields.io/badge/Email-siddhantsingh026%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:siddhantsingh026@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ssingh1109-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ssingh1109)

![Focus](https://img.shields.io/badge/Core_Stack-Python_%7C_SQL_Server_%7C_C%23_.NET_%7C_Panel_%7C_FastAPI-1E3A5F?style=flat-square)
![Automation](https://img.shields.io/badge/Dev_Loop-Claude_Code_%2B_MCP_%2B_CI%2FCD-0F766E?style=flat-square)
![Philosophy](https://img.shields.io/badge/Motto-Offline--First_%26_Tested-1D4ED8?style=flat-square)

</div>

---

## `whoami.py`

```python
class SiddhantSingh:
    role       = "Full-Stack Developer & Acting Scrum Master @ EG A/S (Xena ERP)"
    education  = "B.Tech ECE + Minor in Fundamentals of Computing, MIT Manipal '25"
    time_zones = ["IST (India)", "CET/CEST (Denmark) — fluent in cross-border stand-ups"]
    obsession  = "Turning messy spreadsheets, dusty Colab notebooks & manual ops into clean src-layout systems"
    hard_rule  = "If it doesn't pass pytest, ruff, and mypy (and run offline with zero API keys), it's a prototype."
    fun_fact   = "Once hunted down an `8 > 0` bug silently dropping negative-quantity tasks from ERP invoices. Still proud."
```

> **Quick TL;DR:** I ship C#/.NET accounting & reporting features used by thousands of Danish and Nordic businesses at **EG A/S (Xena ERP)**, run sprint ceremonies across India–Denmark teams, and obsess over clean Python analytics architectures, star-schema data warehouses, grounded AI (no hallucinated math allowed!), and custom **Claude Code** developer automation.

---

## Flagship Projects (The Big Four)

All four below run cleanly out of the box with **offline-first defaults**, modular architecture, automated reporting or APIs, and **green CI** (`pytest`, `ruff`, `mypy`).

| Project | What It Solves | Stack | Highlights |
| :--- | :--- | :--- | :--- |
| **[SpendWatch](https://github.com/ssingh1109/spendwatch)**<br/>*Cash-Flow & Spend-Leak Auditor* | Exposes silent subscription price hikes, duplicate debits & late-night Swiggy creep across bank/CC/UPI ledgers | `Python OOP` · `Panel` · `T-SQL` · `SCD2` · `OpenPyXL` · `Jinja2` · `GitHub Actions` | SQL Server star schema + SCD Type 2 upsert proc + SQLite adapter · 5-tab interactive dashboard · 5-yr savings simulator · scheduled monthly HTML/Excel reports · grounded AI summary (zero hallucinated numbers) |
| **[Tempo](https://github.com/ssingh1109/tempo)**<br/>*Productivity & Time Intelligence* | Tracks how you actually spend time vs. how you *think* you spend it, with anomaly detection & ML duration forecasts | `Python` · `Panel` · `Plotly` · `PostgreSQL` · `SQLAlchemy` · `scikit-learn` · `Docker` | Layered modular monolith (`UI → Services → Analytics → Repos`) · 13-entity Alembic schema · Ridge vs. GBDT baseline-first predictor · idempotent APScheduler PDF/CSV reports · read-only AI assistant |
| **[Hybrid RAG Lab](https://github.com/ssingh1109/RAG-Model)**<br/>*`RAG-Model` v2* | Side-by-side retrieval playground rebuilt from a Colab notebook — zero GPU or API keys needed to explore | `Python` · `FastAPI` · `Streamlit` · `BM25` · `scikit-learn` · `SQLite` · `Docker` | **7 retrieval strategies** (Dense, MMR, BM25, Hybrid RRF, Parent-Doc, Multi-Query, Compression) · SHA-256 dedup · inline `[S1]/[S2]` citations & abstention · 9-endpoint REST API · `MRR = 1.000` on smoke suite |
| **[TalentLens ATS](https://github.com/ssingh1109/Custom-ATS)**<br/>*`Custom-ATS` v2* | Explainable multi-candidate resume scoring & recruiter Q&A without throwing away pages 2+ or blindly trusting an LLM | `Python` · `FastAPI` · `Streamlit` · `pypdf` · `python-docx` · `BM25` · `SQLite` · `Docker` | All-page PDF/DOCX/TXT/MD parser · 90+ skill taxonomy with aliases · deterministic **5-dimension scoring engine** · per-resume BM25 + TF-IDF RRF RAG quotes · optional Gemini/OpenAI deep review |

---

## More Builds — The `v1 → v2` Glow-Up Lab

I have a slightly unhinged hobby: revisiting old student projects and Colab notebooks and rebuilding them into **production-minded v2 platforms** with real architecture, tests, Dockerfiles, and offline fallbacks.

| Repo | v1 (Where It Started) | v2 (What It Is Now) |
| :--- | :--- | :--- |
| **[DriveX v2](https://github.com/ssingh1109/DriveX_Project)** | 112-line script stuffing Excel rows into flat text | Dual-engine **SQLite analytical warehouse** (guarded read-only SQL sandbox) + **BM25 + TF-IDF RRF** hybrid search over row cards + built-in Web Studio UI |
| **[SentinelVision v2](https://github.com/ssingh1109/Violence-Detection-ML-Model)** | First-20-frames-only VGG16 + LSTM notebook | Uniform sliding-window sampler · 14 interpretable motion/jerk features · 5-fold stratified CV · **hysteresis anti-flap alerting state machine** · SQLite human-in-the-loop incident audit UI |
| **[SyncForge v2](https://github.com/ssingh1109/Wav2Lip-Lip-Syncing-Model)** | Hardcoded `D:\wav2lip-HD-main\` notebook & broken deps | Pluggable `LipSyncEngine` pipeline · audio RMS/VAD · EMA jitter smoothing · sync QA report · **consent gate + C2PA-inspired provenance manifest** |
| **[CineScout v2](https://github.com/ssingh1109/CineScout-Effortless-Movie-Discovery)** | Untyped React app leaking API keys in browser bundle | **React 19 + TypeScript + Tailwind v4 + FastAPI + SQLite** monorepo · server-side TMDb proxy with TTL cache · **TF-IDF mood/vibe recommender** · 32-film offline catalog |
| **[ARCONS Portfolio](https://github.com/ssingh1109/arcons-architecture)** | — | Warm, minimal bilingual (**English / हिन्दी**) architectural portfolio website for ARCONS (Est. 1997, Prayagraj) |

<details>
<summary><b>Click to see how my typical analytics & AI architecture fits together</b></summary>

```mermaid
flowchart LR
    A["Messy Real-World Inputs<br/>(CSVs · PDFs · DOCX · Logs · Video)"] --> B["Typed Parsers & Validators<br/>(OOP · Pydantic · SHA-256 Dedup)"]
    B --> C["Storage Layer<br/>(SQL Server T-SQL · PostgreSQL · SQLite)"]
    C --> D["Deterministic Analytics & Retrieval<br/>(Pandas · SQL CTEs · SCD2 · BM25 + RRF)"]
    D --> E["Grounded AI Layer (Optional)<br/>(Verified KPIs / Citations · Offline Fallback)"]
    D --> F["Interfaces & Automation<br/>(Panel · Streamlit · FastAPI · PDF/Excel · CI)"]
```

*Core philosophy: get the math, SQL, and tests right first — treat the LLM as a polite narrator with strict guardrails, never as the calculator.*

</details>

---

## AI & Automation Playground

I love playing around with AI tools like **Claude** and **Gemini**, exploring new automation workflows, experimenting with MCP & agents, and building clever little helpers that take repetitive work off my plate. Always curious, always tinkering!

---

## Technical Toolkit

### Languages & Analytics
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL_(T--SQL%20%7C%20PG%20%7C%20MySQL)-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![C#](https://img.shields.io/badge/C%23_(.NET)-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JS_(Knockout%20%7C%20React)-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

### Data, Warehousing & Reporting
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![HoloViz Panel](https://img.shields.io/badge/HoloViz_Panel-1D4ED8?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)

### AI, RAG, Backend & Quality
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/ruff-000000?style=flat-square&logo=ruff&logoColor=white)
![mypy](https://img.shields.io/badge/mypy-2A6DB2?style=flat-square)

---

## Certifications

- **[Microsoft Full-Stack Developer](https://coursera.org/share/edf024a4a73fddb4aebf4ddc844c8b80)** — Microsoft, Coursera
- **[Generative AI with Large Language Models](https://www.coursera.org/account/accomplishments/verify/87UX7HEZBD1L)** — DeepLearning.AI, Coursera
- **[Data Analytics](https://coursera.org/share/5781110c04639fe572c523059138e3e0)** — Meta, Coursera (2024)
- **[Machine Learning with Python](https://coursera.org/share/84aeb42d0633e58c082c9a770da6acbc)** — IBM, Coursera (2024)
- **Anthropic *(In Progress)*:** Claude Certified Developer (CCDV-F) · Claude Certified Architect (CCAR-F)

---

## Slightly Unserious Engineering Rules

1. **No mystery magic numbers** — especially when a single `8 > 0` can ruin someone's invoice.
2. **Offline-first or bust** — if a recruiter clones a repo without an API key, it should still *wow* them in 30 seconds.
3. **Receipts over vibes** — SQL KPIs, `[S1]` citations, CV MAE scores, and green CI badges beat buzzwords every day.
4. **Always check the `SCD2` diff** — yes, Netflix really did quietly bump your plan.

---

<div align="center">

### Let's Build (or Debug) Something Cool!

Connect with me on [LinkedIn](https://www.linkedin.com/in/siddhantsingh603/).

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/siddhantsingh603/)
[![Email](https://img.shields.io/badge/Say_Hi_via_Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:siddhantsingh026@gmail.com)

*Crafted with caffeine, SQL CTEs, and an unreasonable amount of respect for passing CI.*

</div>
