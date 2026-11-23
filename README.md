# Hi, I'm Colin 👋

<div align="left">
  <a href="https://colin-j-emmanuel.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-colin--j--emmanuel.vercel.app-1b2650?style=for-the-badge" alt="Portfolio">
  </a>
  <a href="https://www.linkedin.com/in/colin-j-emmanuel">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn">
  </a>
</div>

I'm an AI-native software engineer and Columbia Computer Science graduate. I build agentic software that takes real actions, ML systems with honest evaluation, and the backends that keep them correct when things go wrong.

I was an AI/ML Fellow with Break Through Tech AI at Cornell Tech, built ML models for satellite radar imagery at Ursa Space Systems, and now help train computer-use agents at Mercor.

**Focus:** AI engineering · Machine learning · Backend development · Full-stack

**Case studies for every project below, with the decisions behind them:** [colin-j-emmanuel.vercel.app](https://colin-j-emmanuel.vercel.app)

---

## Featured projects

### [Sauti](https://github.com/Colin-J-Emmanuel/sauti): a PayPal agent that speaks Swahili
**PayPal AI Hackathon 2026** · [Live demo](https://sauti-yik2.onrender.com/demo) · [3-min video](https://youtu.be/3WlV8Vcl37M) · [Case study](https://colin-j-emmanuel.vercel.app/projects/sauti)

A shopkeeper in Dar es Salaam speaks his sales into WhatsApp. Sauti keeps his books and runs a grocery wallet that each customer's family abroad tops up through PayPal.

- **Stack:** Next.js · Claude (Vercel AI SDK) · PayPal Agent Toolkit · ElevenLabs · WhatsApp Cloud API
- **Highlights:** Credits every payment exactly once, whether PayPal's webhook or a status check reports it first. Money math lives in code, never in the model. Tested against 8 failure cases on the real model and PayPal sandbox.

### [Multi-Agent PR Reviewer](https://github.com/Colin-J-Emmanuel/multi-agent-pr-reviewer): event-driven AI code review
[Case study](https://colin-j-emmanuel.vercel.app/projects/pr-reviewer)

Security, quality, testing and docs agents review every pull request in parallel and post one idempotent comment. The focus is the reliability engineering around the agents, not just an LLM in a loop.

- **Stack:** Python · FastAPI · Redis + ARQ · LangGraph · PostgreSQL + pgvector · LangSmith
- **Highlights:** 8.3 s per review instead of ~21 s sequentially. HMAC-verified webhooks, idempotency at three layers, failure classification with capped retries, and a daily budget checked before any work. Cross-checking cost accounting against LangSmith caught a 50% pricing error.

### [Character-Consistent Generation](https://github.com/Colin-J-Emmanuel/character-consistency-lora): SDXL + LoRA
[Case study](https://colin-j-emmanuel.vercel.app/projects/character-consistency)

A DreamBooth-style LoRA fine-tune that keeps one character recognizable across scenes, and an evaluation harness that measures whether it actually does.

- **Stack:** Python · PyTorch · Stable Diffusion XL · Diffusers · LoRA · CLIP · DINOv2 · SFace
- **Highlights:** Identity score from 0.545 to 0.809 with the adapter, with scene fidelity nearly unchanged. Found that whole-frame and CLIP metrics gave the wrong answer; a face-recognition metric reversed the conclusion.

### [MagicStream](https://github.com/Colin-J-Emmanuel/magicstream): AI-ranked movie streaming
[Live demo](https://magicstream-eight.vercel.app) · [Case study](https://colin-j-emmanuel.vercel.app/projects/magicstream)

An LLM ranks every review once, at write time, so browsing and recommendations never wait on a model.

- **Stack:** Go (Gin) · React + TypeScript · MongoDB Atlas · Groq · Vercel + Google Cloud Run
- **Highlights:** Model output treated as untrusted input (exact-match validation, bounded retries). Auth built from scratch with rotating refresh tokens and reuse detection.

### More
- **[Terminal Coding Agent](https://github.com/Colin-J-Emmanuel/terminal-coding-agent):** a ReAct-loop coding agent that runs generated code in a network-less Docker sandbox. [Case study](https://colin-j-emmanuel.vercel.app/projects/terminal-agent)
- **[The Humor Project](https://github.com/Colin-J-Emmanuel/the-humor-project):** three Next.js apps on a shared Supabase backend for authoring prompt chains and rating AI-generated captions.

---

## Tech stack

**AI, LLMs & agents**
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat)
![RAG](https://img.shields.io/badge/RAG-5A2D82?style=flat)

**Machine learning & data**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

**Backend & frameworks**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat&logo=go&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)

**Data & cloud**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)

---

## Open to roles

Full-time **AI engineering**, **machine learning engineering** and **backend software engineering** roles, especially at early-stage teams shipping real products.

---

## Beyond the code

When I'm not building, you'll find me on the soccer field, at the gym chasing incremental goals, or watching films and series for the storytelling.
