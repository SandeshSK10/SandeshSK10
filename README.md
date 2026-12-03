<h1 align="center">Sandesh Kandel</h1>

<p align="center">
  <b>AI Engineer building guideline-grounded AI that shows its evidence</b><br>
  Research contract at the University of Auckland &nbsp;|&nbsp; Auckland, New Zealand
</p>

<p align="center">
  <a href="https://linkedin.com/in/sandesh-kandel-91b1b137b/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:kandelsandesh241@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## What I'm working on now

- **University of Auckland, research contract (from November 2026).** I'm taking my master's prototype to a production-grade system: an assistant that helps pharmacists and clinicians review antipsychotic medicines for older adults with dementia, using one published guideline.
- **INZCase.com, part-time Full Stack Engineer (since October 2025).** Application features, deployments and CI/CD.
- **Outlier AI, freelance AI Evaluator.** Reviewing and scoring model outputs.
- A journal manuscript on the prototype is in preparation.

I'm looking for **AI Engineer** and **AI Forward Deployed Engineer** roles in New Zealand.

---

## Featured: Deprescribing Assistant (University of Auckland, 2026)

Clinical tools can't let a language model make the decision. This system keeps the two jobs apart: deterministic rules, written from the guideline, decide the outcome. The model only explains it, and its text is shown only if it passes every check.

```mermaid
flowchart LR
    A[Case facts] --> B[Privacy guard]
    B --> C[Guideline rules decide]
    C --> D[Model explains, citing passages]
    D --> E{Verifier: 10 checks}
    E -- pass --> F[Explanation shown]
    E -- fail --> G[Rules' own explanation shown]
```

**How it's built**

- **Rules decide, the model explains.** Outcomes, reasons and citations come only from tested rules. Missing facts are reported as missing and never guessed.
- **A verifier that fails closed.** Ten checks on every explanation: citations must exist and come from the guideline, wording can't be stronger than the source, and no unrecorded fact can be stated as present or absent.
- **Plug-in design.** Each medicine class is a module with its own knowledge pack of checksummed guideline passages, so new classes can be added without touching the core.
- **Engineering quality:**
  - FastAPI and Pydantic v2, `mypy --strict`
  - 469 tests at 96% coverage
  - CI with 9 required checks: lint, types, tests on Python 3.12 to 3.15, dependency audit, secret scan, Docker build and smoke test
  - Multi-architecture images with provenance and an SBOM
- **Model:** an open-weight model through Groq, behind a provider adapter that can be swapped. Every answer is audited, and case text is never stored.

**Now building:** a chat workspace where clinicians describe a case in plain words, confirm the facts the model proposes (each linked to the words it came from), and ask follow-up questions answered only from the guideline. Deployment is on AWS.

> Research prototype. It isn't clinically validated and uses synthetic data only. The code is private to the research project; I'm happy to walk through the design.

---

## Earlier: master's dissertation (AUT, 2026)

The proof of concept for the project above: a retrieval-augmented system with human-in-the-loop review, citation checks and abstention when evidence is missing.

- Moved from a simple retrieval baseline to hybrid retrieval (dense plus BM25, fused with reciprocal rank fusion), then to agentic, corrective retrieval.
- Evaluated retrieval and faithfulness on synthetic cases I wrote: **hit rate 87.5%** and **MRR 0.75** at k=5, mean RAGAS faithfulness **0.78**, with 384 passing tests.

---

## Other projects

| Project | What it does | Tech |
|---|---|---|
| **Camera Motion Classifier** | End-to-end preprocessing, training and evaluation pipeline; 88.1% test accuracy | Python, PyTorch, BiLSTM |
| **Flatmate Finance** | Shared-expense web app that tracks bills and balances between flatmates, deployed through automated CI/CD (team project) | Next.js, AWS ECS, GitHub Actions |
| **Smart Plant Monitor** | IoT pipeline for temperature, humidity, soil moisture and light, with local logging, cloud sync, X.509-authenticated MQTT and recovery from network outages | AWS IoT Core, EC2, S3, MQTT, SQLite |

---

## Experience

**Research contractor, AI engineering**, University of Auckland | Nov 2026 to present
Building a guideline-grounded clinical decision-support prototype from design to deployment.

**Full Stack Engineer (part-time)**, INZCase.com | Oct 2025 to present
Application features, deployments and CI/CD workflows.

**AI Evaluator (freelance)**, Outlier AI
Evaluating and scoring language model outputs.

**Python and Cloud Engineer**, Codekavya Technologies, Nepal | 2024
Jenkins CI/CD pipelines for automated testing and deployment, Python automation for backend data processing, and scripts for server and cloud resource management.

**Python Developer Intern**, Codekavya Technologies, Nepal | 2024
Backend modules following PEP 8, unit tests and debugging before deployment.

---

## Tech stack

| Area | Tools |
|---|---|
| **AI and LLMs** | RAG, hybrid retrieval (BM25, dense, RRF), LLM evaluation (RAGAS), verification and guardrails, Groq, PyTorch, scikit-learn; learning LangGraph and MCP |
| **Backend** | Python, FastAPI, Pydantic, REST APIs, pytest, mypy, uv |
| **Cloud and DevOps** | AWS (EC2, ECS, S3, IoT Core), Docker, GitHub Actions, Jenkins, Linux |
| **Web** | TypeScript, Next.js, React, Node.js |
| **Data** | SQL, PostgreSQL, SQLite, pandas, NumPy, R |

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
</p>

---

## Education

- **Master of Computer and Information Sciences**, Auckland University of Technology (completed 2026)
- **Bachelor of Software Engineering**, Pokhara University, Nepal (2024). Registered Software Engineer, Nepal Engineering Council

---

## Get in touch

I'm interested in reliable AI, agentic systems, and taking AI from prototype to production. If you're hiring or working on trustworthy AI in New Zealand, I'd like to hear from you.

[LinkedIn](https://linkedin.com/in/sandesh-kandel-91b1b137b/) &nbsp;|&nbsp; kandelsandesh241@gmail.com
