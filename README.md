<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:312e81,100:0ea5e9&height=200&section=header&text=Jatin%20Pal&fontSize=56&fontColor=f8fafc&animation=fadeIn&fontAlignY=38&desc=Generative%20AI%20Developer%20%C2%B7%20Agentic%20AI%20%C2%B7%20Full-Stack%20Systems&descAlignY=62&descSize=16" alt="Jatin Pal — Generative AI Developer, Agentic AI, Full-Stack Systems" />

<a href="https://readme-typing-svg.herokuapp.com"><img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&weight=500&size=18&duration=3000&pause=900&color=7DD3FC&center=true&vCenter=true&width=900&lines=Scaling+Hybrid+RAG+to+600K%2B+Enterprise+Employees;Building+Responsible+AI+Guardrails+%26+LLM+Gateways;Ex-Microsoft+M365+Intern+%C2%B7+SIH+National+Winner;1%2C500%2B+Coding+Challenges+Solved+%C2%B7+Always+Shipping" alt="Rotating engineering highlights" /></a>

<br />

<p>
  <a href="https://www.linkedin.com/in/jatin-pal-a9237320a"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://my-portfolio-flax-eight.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Explore-1e293b?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:paljatin479@gmail.com"><img src="https://img.shields.io/badge/Email-Let's_Talk-BB4430?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://leetcode.com/"><img src="https://img.shields.io/badge/LeetCode-Profile-3B3028?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode" /></a>
  <a href="https://www.codechef.com/"><img src="https://img.shields.io/badge/CodeChef-Profile-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef" /></a>
  <a href="https://codeforces.com/"><img src="https://img.shields.io/badge/Codeforces-Profile-1F4B7A?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
</p>

</div>

---

## Prologue · Who I Am

I'm **Jatin Pal**, a **System Engineer (GenAI) at TCS** focused on turning ambitious AI and full-stack ideas into **safe, evidence-grounded, production-ready systems**. My path spans a **Microsoft M365 internship**, a **DRDO internship**, and winning the **Smart India Hackathon (National Grand Finale)**—backed by **Azure AI Engineer (AI-102)** and **AWS Certified Solutions Architect — Associate** credentials.

Today, I build across **Generative AI, Agentic AI, Hybrid RAG, Responsible AI guardrails, and full-stack platforms**. I care deeply about the engineering that makes AI actually trustworthy beyond a demo: tight retrieval pipelines, traceable citations, deterministic access controls, measurable evaluations, and clean interfaces. With **1,500+ coding problems solved** across LeetCode, CodeChef, and Codeforces, I approach system design with sharp algorithmic instincts.

> **Builder philosophy:** make powerful systems practical, make their behavior legible, and make trust part of the architecture—not a feature bolted on later.

---

## Chapter 1 · Production Impact

Selected engineering stories from enterprise and product environments. Click any chapter to inspect the architecture and measurable outcomes.

<details>
<summary><strong>TCS · Enterprise AI Chatbot — Hybrid RAG at 600K+ Employee Scale</strong></summary>
<br />

- **The Problem:** Employees needed fast, accurate internal IT/HR answers without LLM hallucinations on proprietary documents.
- **The Build:** Full-stack AI chatbot powered by **Python, FastAPI, React.js, Ant Design, and LLaMA 3**. Engineered a **Hybrid RAG pipeline** (dense + sparse retrieval + reranking) using **Qdrant** and **mxbai-embed**, deployed on-premises via **Nutanix and Ollama**.
- **The Impact:** Scaled rollout from **5K to 600K+ employees**, cutting hallucinations by **30–35%**.

`retrieval quality → reranking → grounded generation → private infrastructure`

</details>

<details>
<summary><strong>TCS · Responsible AI Guardrails Engine</strong></summary>
<br />

- **The Problem:** Enterprise GenAI apps needed unified prompt/response moderation without every team rebuilding safety from scratch.
- **The Build:** Reusable moderation middleware pairing **rule-based PII & policy validation** with parallel dual-model safety classification using **LlamaGuard and Gemma**, exposed as API-key-authenticated **FastAPI + PostgreSQL + SQLAlchemy** services.
- **The Impact:** Delivered **14-category safety coverage** with per-flag reasoning, enabling seamless onboarding across internal GenAI applications.

`parallel classification → deterministic rules → categorized policy outcomes`

</details>

<details>
<summary><strong>TCS · Centralized LLM API Gateway</strong></summary>
<br />

- **The Problem:** Enterprise GenAI applications required governed, centralized LLM access with transparent token visibility.
- **The Build:** Core gateway services built with **FastAPI, Azure AD auth, and PostgreSQL**, supporting endpoint-specific guardrails, per-model token tracking, and secure onboarding.
- **The Impact:** Unified governance, access control, and cost/usage visibility across LLM integrations.

`identity → governed routing → token visibility → endpoint-aware controls`

</details>

<details>
<summary><strong>Microsoft (M365) · Project Baseline Feature</strong></summary>
<br />

- Shipped planned-versus-actual timeline tracking inside **Microsoft Project**, highlighting per-task deviation states (`ahead / on-track / overrun`) with exact time-delta values.
- Built the complete client-side flow using **React.js, SCSS, and Flux architecture** within a 2-month tenure, then extended it in Microsoft's internal hackathon.

</details>

<details>
<summary><strong>Tawgl · Latency Optimization & Offline-First UX</strong></summary>
<br />

- Diagnosed N+1 query bottlenecks in high-traffic interview workflows and migrated APIs from **JPA to optimized JDBC**, cutting response latency by **40–60%**.
- Integrated service-worker-powered offline support for low-connectivity environments, boosting assessment completion rates by **20%**.

</details>

---

## Chapter 2 · Flagship Build — Tenant Safety Engine

**Tenant Safety Engine** is the open-source evolution of my AI safety and governance work: a practical workspace combining multi-tenant policies, API key lifecycles, safety decisions, and auditable request history.

<p align="left">
  <a href="https://github.com/jack-coder5416/tenant-safety-engine"><img src="https://img.shields.io/badge/Explore-Tenant_Safety_Engine-0f172a?style=for-the-badge&logo=github&logoColor=white" alt="Explore Tenant Safety Engine" /></a>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/SQLAlchemy-334155?style=for-the-badge" alt="SQLAlchemy" />
</p>

<details>
<summary><strong>How It Works · Expand the Request Pipeline</strong></summary>
<br />

```mermaid
flowchart LR
    A[Incoming Request] --> B[Fast Classification +<br/>Deterministic Policy Engine]
    B --> C{Decision Gate}
    C -->|Safe| D[Allow]
    C -->|Flagged| E[Review]
    C -->|PII Found| F[Redact]
    C -->|Violation| G[Block]
    D & E & F & G --> H[(Auditable Tenant-Scoped Log)]
```

Brings tenant isolation, API-key lifecycle management, configurable policies, request monitoring, and explainable decision paths into one deployable workspace.

</details>

---

## Chapter 3 · Recent Builds & Open-Source Stories

| Project | The Story | Link |
| :--- | :--- | :--- |
| **Clinical Evidence Assistant** | Citation-grounded research assistant built to keep every answer tied to verifiable sources via hybrid retrieval and reranking. | [View Repo](https://github.com/jack-coder5416/clinical_evidence_assistant) |
| **AI Travel Planner (Multi-Agent)** | Sequential **CrewAI** pipeline (`City Selection → Local Expert → Concierge`) powered by Serper API, OpenRouter, DeepSeek & Streamlit. | [View Repo](https://github.com/jack-coder5416/travel_planner) |
| **CoderForces Decoded (`CF_Tracker`)** | Live Codeforces problem browser with rating, tag, and difficulty filters built with React, TypeScript & Tailwind CSS. | [View Repo](https://github.com/jack-coder5416/CF_Tracker) |
| **Class_Attendee** | Automated real-time classroom attendance pairing OpenCV face recognition with a Django backend. | [View Repo](https://github.com/jack-coder5416/Class_Attendee) |
| **SpeechToText** | Zero-backend browser voice transcription tool using the Web Speech API and React with instant copy-to-clipboard. | [View Repo](https://github.com/jack-coder5416/SpeechToText) |

<details>
<summary><strong>Explore more experiments</strong></summary>
<br />

Across mobile apps, web interfaces, and AI-assisted workflows, every build starts with one question: **how do I make this simpler to use, more dependable, or genuinely useful?** Browse all 50+ repositories on my [GitHub Repositories tab](https://github.com/jack-coder5416?tab=repositories).

</details>

---

## Chapter 4 · Credentials, Wins & Arsenal

<table>
<tr>
<td width="50%" valign="top">

### Certifications
- **Microsoft Certified:** Azure AI Engineer Associate (`AI-102`)
- **Microsoft Certified:** Azure AI Fundamentals (`AI-900`)
- **AWS Certified:** Solutions Architect — Associate

</td>
<td width="50%" valign="top">

### Wins & Milestones
- **Smart India Hackathon 2022** — National Winner
- **TCS AI Friday Hackathon** — National Runner-Up
- **Meta Global Hackathon** — Global Rank 406 · Asia 180
- **VOSAP '22 International** — 3rd Prize
- **1,500+ coding problems** solved across platforms

</td>
</tr>
</table>

### Toolkit

**AI & LLM Systems**  
![LLaMA 3](https://img.shields.io/badge/LLaMA_3-334155?style=flat-square) ![Gemma](https://img.shields.io/badge/Gemma-334155?style=flat-square) ![LlamaGuard](https://img.shields.io/badge/LlamaGuard-334155?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-334155?style=flat-square&logo=qdrant&logoColor=white) ![CrewAI](https://img.shields.io/badge/CrewAI-334155?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-334155?style=flat-square&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-334155?style=flat-square) ![Hybrid RAG](https://img.shields.io/badge/Hybrid_RAG-334155?style=flat-square)

**Backend & APIs**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django REST Framework](https://img.shields.io/badge/Django%2FDRF-092E20?style=flat-square&logo=django&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-334155?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Azure AD](https://img.shields.io/badge/Azure_AD-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![AsyncIO](https://img.shields.io/badge/AsyncIO-334155?style=flat-square)

**Frontend & UI**  
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8) ![Ant Design](https://img.shields.io/badge/Ant_Design-1677FF?style=flat-square&logo=antdesign&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Flux](https://img.shields.io/badge/Flux-334155?style=flat-square)

**Cloud & DevTools**  
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white) ![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nutanix](https://img.shields.io/badge/Nutanix-334155?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

---

## Epilogue · Live GitHub Telemetry & Connect

<div align="center">

<a href="https://github.com/jack-coder5416"><img height="170" src="https://github-readme-stats.vercel.app/api?username=jack-coder5416&show_icons=true&rank_icon=github&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Jatin's GitHub stats" /></a>
<a href="https://github.com/jack-coder5416?tab=repositories"><img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jack-coder5416&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top languages in Jatin's public repositories" /></a>

<br /><br />

<a href="https://github.com/jack-coder5416"><img src="https://streak-stats.demolab.com?user=jack-coder5416&theme=tokyonight&hide_border=true&background=0d1117" alt="Jatin's GitHub contribution streak" /></a>

<br /><br />

### Have a GenAI or RAG architecture question, a collaboration in mind, or a product to build?

Always glad to talk through system design, compare notes on responsible AI, or help ship something meaningful.  
**[Send an Email](mailto:paljatin479@gmail.com)** · **[Connect on LinkedIn](https://www.linkedin.com/in/jatin-pal-a9237320a)** · **[Visit Portfolio](https://my-portfolio-flax-eight.vercel.app/)**

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:312e81,100:0f172a&height=100&section=footer" alt="Footer wave" />
