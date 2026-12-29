<div align="center">

<!-- Animated Header Wave -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,45:1e1b4b,100:0ea5e9&height=210&section=header&text=Jatin%20Pal&fontSize=58&fontColor=f8fafc&animation=fadeIn&fontAlignY=38&desc=Generative%20AI%20Engineer%20%E2%80%A2%20Agentic%20AI%20%E2%80%A2%20Full-Stack%20Architect&descAlignY=63&descSize=16" alt="Jatin Pal Header" />

<!-- Dynamic Typing Tagline -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&multiline=false&width=850&lines=Scaling+Hybrid+RAG+Systems+to+600K%2B+Enterprise+Users;Engineering+Responsible+AI+Guardrails+%26+LLM+Gateways;Ex-Microsoft+M365+Intern+%E2%80%A2+SIH+National+Winner;Azure+AI+(AI-102)+%E2%80%A2+AWS+Solutions+Architect+%E2%80%A2+1500%2B+DSA" alt="Typing SVG" />
</a>

<br />

<!-- Profile Views & Social Action Bar -->
<p align="center">
  <a href="https://www.linkedin.com/in/jatin-pal-a9237320a"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://my-portfolio-flax-eight.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Portfolio" /></a>
  <a href="mailto:paljatin479@gmail.com"><img src="https://img.shields.io/badge/Email_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://leetcode.com/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="https://www.codechef.com/"><img src="https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef" /></a>
  <a href="https://codeforces.com/"><img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
</p>

<img src="https://komarev.com/ghpvc/?username=jack-coder5416&label=PROFILE+VIEWS&color=0ea5e9&style=flat-square" alt="Profile views" />

</div>

---

### `whoami` · The Engineer Behind the Code

```yaml
name: Jatin Pal
role: System Engineer — Generative AI @ TCS
background: Ex-Microsoft Intern (M365) | Ex-DRDO Intern | SIH '22 National Winner
certifications:
  - Microsoft Certified: Azure AI Engineer Associate (AI-102)
  - Microsoft Certified: Azure AI Fundamentals (AI-900)
  - AWS Certified Solutions Architect — Associate
focus:
  - Production Hybrid RAG & Enterprise LLM Gateways
  - Responsible AI Guardrails & Multi-Tenant Safety
  - Agentic AI Workflows (CrewAI, LangChain)
problem_solving: 1,500+ algorithmic problems solved
motto: "Make powerful AI practical, legible, and trustworthy by design."
```

---

### Chapter 1 · Production Impact (Enterprise Stories)

> Click any card below to expand the engineering architecture and real-world impact.

<details open>
<summary><b>1. Enterprise AI Chatbot — Hybrid RAG at 600K+ Employee Scale (TCS)</b></summary>
<br />

- **Challenge:** Deliver fast, accurate IT/HR answers across an enterprise without LLM hallucinations on proprietary docs.
- **Architecture:** Engineered a full-stack chatbot (`Python`, `FastAPI`, `React.js`, `Ant Design`, `LLaMA 3`) backed by a **Hybrid RAG pipeline** (dense + sparse retrieval + reranking) in **Qdrant** with `mxbai-embed`, deployed on-prem via **Nutanix & Ollama**.
- **Outcome:** Scaled rollout from **5K → 600K+ employees**, slashing hallucinations by **30–35%**.

</details>

<details>
<summary><b>2. Responsible AI Guardrails Engine (TCS)</b></summary>
<br />

- **Challenge:** Enterprise GenAI apps needed centralized moderation without every team rebuilding safety layers.
- **Architecture:** Built reusable middleware combining deterministic **PII & policy validation** with parallel dual-model safety classification (**LlamaGuard + Gemma**), served via API-key-authenticated `FastAPI` + `PostgreSQL` + `SQLAlchemy`.
- **Outcome:** Achieved **14-category safety coverage** with per-flag reasoning, adopted across internal GenAI apps.

</details>

<details>
<summary><b>3. Centralized LLM API Gateway (TCS)</b></summary>
<br />

- **Challenge:** Govern LLM access with transparent token accounting and per-endpoint policies.
- **Architecture:** Built core gateway components using `FastAPI`, `Azure AD`, and `PostgreSQL` for secure onboarding, endpoint-specific guardrails, and per-model token tracking.
- **Outcome:** Unified governance and usage visibility across enterprise LLM integrations.

</details>

<details>
<summary><b>4. Project Baseline Feature — Microsoft Project (M365 Internship)</b></summary>
<br />

- Shipped planned-vs-actual timeline tracking with per-task deviation states (`ahead / on-track / overrun`) and exact time-delta indicators.
- Built end-to-end client architecture in `React.js`, `SCSS`, and `Flux` within a 2-month tenure; extended the feature in Microsoft's internal hackathon.

</details>

<details>
<summary><b>5. Latency Optimization & Offline-First Architecture (Tawgl)</b></summary>
<br />

- Eliminated N+1 query bottlenecks by migrating `JPA → optimized JDBC`, cutting response latency by **40–60%**.
- Integrated service-worker offline mode for low-connectivity regions, lifting assessment completion rates by **20%**.

</details>

---

### Chapter 2 · Flagship Open-Source Build

<table width="100%">
<tr>
<td width="100%">

#### 🛡️ [Tenant Safety Engine](https://github.com/jack-coder5416/tenant-safety-engine)
The open-source evolution of my enterprise AI safety work: a multi-tenant control room for **AI safety policies, API key lifecycles, request moderation, and auditable decision history**.

`FastAPI` • `React` • `TypeScript` • `SQLAlchemy`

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

<a href="https://github.com/jack-coder5416/tenant-safety-engine"><img src="https://img.shields.io/badge/View_Repository-0f172a?style=for-the-badge&logo=github&logoColor=white" alt="Tenant Safety Engine Repo" /></a>

</td>
</tr>
</table>

---

### Chapter 3 · Selected Builds & Open-Source Stories

| Project | The Story | Stack | Repo |
| :--- | :--- | :--- | :---: |
| **Clinical Evidence Assistant** | Citation-grounded research assistant using hybrid retrieval, reranking & validated sources. | `Python` `RAG` `FastAPI` | [Explore](https://github.com/jack-coder5416/clinical_evidence_assistant) |
| **AI Travel Planner** | Sequential multi-agent **CrewAI** pipeline (`City Selection → Local Expert → Concierge`) with live search. | `CrewAI` `DeepSeek` `Streamlit` | [Explore](https://github.com/jack-coder5416/travel_planner) |
| **CoderForces Decoded** | Live Codeforces problem browser with rating, tag & difficulty filters via REST API. | `React` `TypeScript` `Tailwind` | [Explore](https://github.com/jack-coder5416/CF_Tracker) |
| **Class_Attendee** | Automated real-time classroom attendance via live OpenCV face recognition. | `Django` `OpenCV` `Python` | [Explore](https://github.com/jack-coder5416/Class_Attendee) |
| **SpeechToText** | Zero-backend browser voice transcription using the Web Speech API. | `React` `Web Speech API` | [Explore](https://github.com/jack-coder5416/SpeechToText) |

---

### Chapter 4 · Tech Arsenal & Recognition

<div align="center">

<p><b>AI, LLMs & Retrieval</b></p>
<p>
  <img src="https://img.shields.io/badge/LLaMA_3-1e293b?style=flat-square&logo=meta&logoColor=white" />
  <img src="https://img.shields.io/badge/Gemma-1e293b?style=flat-square&logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/LlamaGuard-1e293b?style=flat-square" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/CrewAI-1e293b?style=flat-square" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white" />
</p>

<p><b>Backend, Frontend & Cloud</b></p>
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
</p>

</div>

| 🏆 Key Wins & Recognition | |
| :--- | :--- |
| **Smart India Hackathon 2022** | National Grand Finale Winner |
| **TCS AI Friday Hackathon** | National Runner-Up |
| **Meta Global Hackathon** | Global Rank 406 • Asia Rank 180 |
| **VOSAP '22 International** | 3rd Prize (Assistive Technology) |
| **Competitive Programming** | 1,500+ Problems Solved |

---

### Epilogue · Live Telemetry

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=jack-coder5416&show_icons=true&rank_icon=github&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Jatin's GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jack-coder5416&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top languages" />

<br /><br />

<img src="https://streak-stats.demolab.com?user=jack-coder5416&theme=tokyonight&hide_border=true&background=0d1117" alt="GitHub streak" />

<br /><br />

**Let's build something reliable, smart, and meaningful.**  
[Email](mailto:paljatin479@gmail.com) • [LinkedIn](https://www.linkedin.com/in/jatin-pal-a9237320a) • [Portfolio](https://my-portfolio-flax-eight.vercel.app/)

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1e1b4b,100:0f172a&height=95&section=footer" alt="Footer wave" />
