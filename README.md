<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:312e81,100:0ea5e9&height=190&section=header&text=Jatin%20Pal&fontSize=54&fontColor=f8fafc&animation=fadeIn&fontAlignY=38&desc=Generative%20AI%20Developer%20%C2%B7%20Agentic%20AI%20%C2%B7%20Full-Stack%20Systems&descAlignY=60&descSize=16" alt="Jatin Pal — Generative AI Developer, Agentic AI, Full-Stack Systems" />

<a href="https://readme-typing-svg.herokuapp.com"><img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&size=17&duration=3200&pause=900&color=7DD3FC&center=true&vCenter=true&width=900&lines=Engineering+RAG+for+600K%2B+enterprise+employees;Building+Responsible+AI+guardrails+and+LLM+gateways;Ex-Microsoft+M365+Intern+%C2%B7+SIH+National+Winner;1%2C500%2B+coding+problems+solved" alt="Rotating engineering highlights" /></a>

<p>
  <a href="https://www.linkedin.com/in/jatin-pal-a9237320a"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://my-portfolio-flax-eight.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Explore-334155?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:paljatin479@gmail.com"><img src="https://img.shields.io/badge/Email-Let's_talk-BB4430?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://leetcode.com/"><img src="https://img.shields.io/badge/LeetCode-Profile-3B3028?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode" /></a>
  <a href="https://www.codechef.com/"><img src="https://img.shields.io/badge/CodeChef-Profile-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef" /></a>
  <a href="https://codeforces.com/"><img src="https://img.shields.io/badge/Codeforces-Profile-1F4B7A?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
</p>

</div>

## Prologue · Who I Am

I'm **Jatin Pal**, a **System Engineer (GenAI) at TCS**, and a builder focused on turning ambitious AI and full-stack ideas into **safe, evidence-grounded, production-ready systems**. My path includes a **Microsoft M365 internship**, a **DRDO internship**, and being a **Smart India Hackathon National Winner**. I'm an **Azure AI Engineer (AI-102)** and an **AWS Certified Solutions Architect — Associate**.

Today, I work across **Generative AI, Agentic AI, retrieval-augmented generation, responsible AI guardrails, and full-stack platforms**. I like engineering the parts that make an AI feature useful beyond a demo: relevant context, traceable answers, thoughtful access controls, measurable behavior, and an interface people can actually use. I have solved **1,500+ problems across LeetCode, CodeChef, and Codeforces**—practice that continues to shape how I break down difficult systems.

> **Builder philosophy:** make powerful systems practical, make their behavior legible, and make trust part of the design—not a feature bolted on later.

## Chapter 1 · Production Impact

A few selected stories from enterprise and product engineering. The work below reflects the projects and outcomes I can share; implementation details are kept at an appropriate level.

<details>
<summary><strong>TCS · Enterprise AI Chatbot — RAG at 600K+ employee scale</strong></summary>
<br />

Built a hybrid retrieval-augmented generation experience for an enterprise audience of **600K+ employees**. Dense and sparse retrieval, followed by reranking, helped surface better context for responses. The system used **Qdrant**, **LLaMA 3**, and **mxbai-embed**, with an on-premises deployment path using **Nutanix and Ollama**. The resulting approach cut hallucinations by **30–35%**.

**Engineering thread:** retrieval quality → reranking → grounded generation → private infrastructure.

</details>

<details>
<summary><strong>TCS · Responsible AI Guardrails Engine</strong></summary>
<br />

Developed a layered safety approach that runs **LlamaGuard and Gemma in parallel** for dual-model safety classification, then applies deterministic rules for **PII and policy checks**. The policy layer covers **14 categories**, combining model signals with explicit, reviewable controls.

**Engineering thread:** parallel classification → rule-based checks → categorized policy outcomes.

</details>

<details>
<summary><strong>TCS · Centralized LLM API Gateway</strong></summary>
<br />

Built a centralized gateway with **FastAPI** and **Azure AD authentication**, adding per-model token tracking and endpoint-specific guardrails. The gateway makes access, usage visibility, and safety behavior easier to manage across LLM integrations.

**Engineering thread:** identity → governed routing → token visibility → endpoint-aware controls.

</details>

<details>
<summary><strong>Microsoft (M365) · Project Baseline</strong></summary>
<br />

Shipped planned-versus-actual timeline tracking in a React experience, working with **React, SCSS, and Flux** to make project progress easier to understand and follow.

</details>

<details>
<summary><strong>Tawgl · Performance and offline-first experience</strong></summary>
<br />

Migrated persistence from **JPA to JDBC**, reducing latency by **40–60%**, and added service-worker-powered offline behavior that improved completion rates by **20%**.

</details>

## Chapter 2 · Flagship Build — Tenant Safety Engine

**Tenant Safety Engine** is my open-source evolution of the AI safety and platform-governance problems I work on: a practical workspace for multi-tenant policies, API access, safety decisions, and audit history.

<a href="https://github.com/jack-coder5416/tenant-safety-engine"><img src="https://img.shields.io/badge/Explore-Tenant_Safety_Engine-111827?style=for-the-badge&logo=github&logoColor=white" alt="Explore Tenant Safety Engine" /></a>

| FastAPI | React | TypeScript | SQLAlchemy |
| --- | --- | --- | --- |

<details>
<summary><strong>How it works · open the request path</strong></summary>
<br />

```text
┌───────────────┐     ┌─────────────────────────────────────┐
│   Request     │ ──▶ │ Fast classification + deterministic │
└───────────────┘     │ policy engine                       │
                      └──────────────────┬──────────────────┘
                                         ▼
                      ┌─────────────────────────────────────┐
                      │ Allow · Review · Redact · Block     │
                      └──────────────────┬──────────────────┘
                                         ▼
                      ┌─────────────────────────────────────┐
                      │ Auditable, tenant-scoped log        │
                      └─────────────────────────────────────┘
```

The repository brings tenant roles, API-key lifecycle management, configurable policies, request monitoring, and an explainable decision path into one deployable workspace.

</details>

## Chapter 3 · Recent Builds & Open-Source Stories

| Project | The story | Repository |
| --- | --- | --- |
| **Clinical Evidence Assistant** | A research assistant designed to keep answers connected to sources: hybrid retrieval, reranking, and validated citations. | [Read the build](https://github.com/jack-coder5416/clinical_evidence_assistant) |
| **AI Travel Planner · Multi-Agent** | A sequential CrewAI itinerary team—**City Selection → Local Expert → Concierge**—using Serper, OpenRouter, DeepSeek, and a Streamlit UI. | [Read the build](https://github.com/jack-coder5416/travel_planner) |
| **CoderForces Decoded · CF_Tracker** | A live Codeforces problem browser with useful filters, built with React, TypeScript, and Tailwind. | [Explore CF_Tracker](https://github.com/jack-coder5416/CF_Tracker) |
| **Class_Attendee** | Real-time attendance, bringing OpenCV face recognition together with a Django app. | [Explore Class_Attendee](https://github.com/jack-coder5416/Class_Attendee) |
| **SpeechToText** | A zero-backend transcription tool using the browser's Web Speech API and React. | [Explore SpeechToText](https://github.com/jack-coder5416/SpeechToText) |

<details>
<summary><strong>More of the build log</strong></summary>
<br />

From mobile apps and web interfaces to AI-assisted workflows, the projects share a recurring question: **how can this idea become simpler to use, more dependable, or more useful to someone?** Browse the [full repository collection](https://github.com/jack-coder5416?tab=repositories) for more experiments and earlier builds.

</details>

## Chapter 4 · Credentials, Wins & Arsenal

### Credentials

- **Microsoft Certified: Azure AI Engineer Associate (AI-102)**
- **Microsoft Certified: Azure AI Fundamentals (AI-900)**
- **AWS Certified Solutions Architect — Associate**

### Wins & milestones

- **Smart India Hackathon 2022 — National Winner**
- **TCS AI Friday — National Runner-Up**
- **Meta Global Hackathon — Global rank 406, Asia rank 180**
- **VOSAP '22 — 3rd Prize**
- **1,500+ coding challenges** across LeetCode, CodeChef, and Codeforces

### Toolkit

**AI & LLM Systems**  
![LLaMA 3](https://img.shields.io/badge/LLaMA_3-334155?style=flat-square) ![Gemma](https://img.shields.io/badge/Gemma-334155?style=flat-square) ![LlamaGuard](https://img.shields.io/badge/LlamaGuard-334155?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-334155?style=flat-square&logo=qdrant&logoColor=white) ![CrewAI](https://img.shields.io/badge/CrewAI-334155?style=flat-square) ![LangChain](https://img.shields.io/badge/LangChain-334155?style=flat-square&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-334155?style=flat-square) ![Hybrid RAG](https://img.shields.io/badge/Hybrid_RAG-334155?style=flat-square)

**Backend & APIs**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django REST Framework](https://img.shields.io/badge/Django%2FDRF-092E20?style=flat-square&logo=django&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-334155?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Azure AD](https://img.shields.io/badge/Azure_AD-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![AsyncIO](https://img.shields.io/badge/AsyncIO-334155?style=flat-square)

**Frontend & UI**  
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8) ![Ant Design](https://img.shields.io/badge/Ant_Design-1677FF?style=flat-square&logo=antdesign&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Flux](https://img.shields.io/badge/Flux-334155?style=flat-square)

**Cloud & DevTools**  
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white) ![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nutanix](https://img.shields.io/badge/Nutanix-334155?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

## Epilogue · Live GitHub Telemetry & Connect

<div align="center">

<a href="https://github.com/jack-coder5416"><img height="170" src="https://github-readme-stats.vercel.app/api?username=jack-coder5416&show_icons=true&rank_icon=github&theme=tokyonight&hide_border=true" alt="Jatin's GitHub stats" /></a>
<a href="https://github.com/jack-coder5416?tab=repositories"><img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jack-coder5416&layout=compact&langs_count=8&theme=tokyonight&hide_border=true" alt="Top languages in Jatin's public repositories" /></a>

<br />

<a href="https://github.com/jack-coder5416"><img src="https://streak-stats.demolab.com?user=jack-coder5416&theme=tokyonight&hide_border=true" alt="Jatin's GitHub contribution streak" /></a>

### Have a GenAI or RAG architecture question, a collaboration in mind, or a product to build?

I'm always glad to talk through ideas, compare notes on responsible AI, or help ship a thoughtful product. [Reach out by email](mailto:paljatin479@gmail.com) or connect on [LinkedIn](https://www.linkedin.com/in/jatin-pal-a9237320a).

</div>

---

**Quick link check:** Confirm the external profile URLs and usernames for [LeetCode](https://leetcode.com/), [CodeChef](https://www.codechef.com/), and [Codeforces](https://codeforces.com/) so these badges can point directly to your profiles. The project rows currently link to their GitHub repositories; add live demo URLs if you want those surfaced too.
