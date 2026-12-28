<p align="center">
  <img src="../assets/banner-oss.svg" alt="Mohit Anand — AI and Full-Stack Engineer, open source contributor" width="100%">
</p>

<div align="center">

# Mohit Anand

**AI & Full-Stack Engineer · Open Source**

Kerala, India · [Portfolio](https://coughlmao.github.io/Portfolio-Website) ·
[LinkedIn](https://www.linkedin.com/in/mohit-anand-560698231) ·
[Email](mailto:anandm.mohit@gmail.com)

![contributions](https://img.shields.io/badge/300%2B-contributions-blue?style=flat-square)
![OSS items](https://img.shields.io/badge/30-OSS%20items-green?style=flat-square)
![completed](https://img.shields.io/badge/25-completed-blue?style=flat-square)
![in review](https://img.shields.io/badge/5-in%20review-yellow?style=flat-square)
![projects](https://img.shields.io/badge/13-projects-purple?style=flat-square)

</div>

I like the space between a demo and a deploy: LangGraph orchestration, retrieval,
tool execution, streaming responses, and the unglamorous parts that make an agent
useful — evaluation, persistence, retries, and CI.

> **Looking for:** a maintainer or maintainer-track role where I can help projects
> become easier to understand, safer to run, and simpler to contribute to.

## Why maintainership

My OSS work has been mostly documentation, CI, localization, and policy/edge-case
fixes — the work that determines whether a project is usable after the demo. I
have built and shipped full-stack and agentic systems too, so I can connect
maintainer work to real product behavior instead of treating it as process alone.

## Where I've contributed

My OSS Contributions board tracks 30 items across 13 repositories: 25 completed,
5 in review (as of Dec 2026).

| Theme | Work | Where |
| --- | --- | --- |
| **Documentation architecture** | Configuration chooser, schema-path defaults, comparator guides, API reference, index routing, and removing duplicated/history-heavy pages. | [awslabs/stickler](https://github.com/awslabs/stickler) (7 done · 3 in review) |
| **CI and developer workflows** | Logger buffering/idempotency fixes, cancelled-job handling, Markdown link checks, Windows CI, and publish workflows. | [aws-powertools](https://github.com/aws-powertools/powertools-lambda-python), [itsOmidKarami/kraft](https://github.com/itsOmidKarami/kraft), [layer8labs8/ci-agent-audit](https://github.com/layer8labs8/ci-agent-audit), [aplicy-com/guarded-trader](https://github.com/aplicy-com/guarded-trader), [tokibito/django-tasks-cloud-tasks](https://github.com/tokibito/django-tasks-cloud-tasks) |
| **Localization** | Hindi, French knowledge-graph, and Russian UI/API coverage. | [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) (3 done) |
| **Policy, safety, and edge cases** | Guardrails for PowerShell harness settings and model-weight publishing; empty-decision scoring; tolerance and LLM-judge fixes; shell-script agent detection. | [Cygnux-Labs/Tracekit](https://github.com/Cygnux-Labs/Tracekit), [awslabs/stickler](https://github.com/awslabs/stickler), [layer8labs8/ci-agent-audit](https://github.com/layer8labs8/ci-agent-audit) |
| **Examples and integrations** | LangChain/LangGraph example for a chemistry MCP server; MCP OAuth spike; MCP transport warnings. | [MysterionRise/pubchem-finder](https://github.com/MysterionRise/pubchem-finder), [hivegate-ai/hivegate](https://github.com/hivegate-ai/hivegate) |
| **Ecosystem work** | TEAMSCALE environment aliases and a replay/analysis figure. | [saloni-garg/AgentLab](https://github.com/saloni-garg/AgentLab) (2 done) |
| **Platform features** | Docker support and documentation. | [Anas660/claude-seo-desk](https://github.com/Anas660/claude-seo-desk) (1 in review) |

Selected merged PRs: [#846](https://github.com/awslabs/stickler/pull/846) ·
[#761](https://github.com/awslabs/stickler/pull/761) ·
[#760](https://github.com/awslabs/stickler/pull/760) ·
[#759](https://github.com/awslabs/stickler/pull/759) ·
[#758](https://github.com/awslabs/stickler/pull/758) ·
[#757](https://github.com/awslabs/stickler/pull/757) ·
[#641](https://github.com/awslabs/stickler/pull/641) ·
[#8865](https://github.com/aws-powertools/powertools-lambda-python/pull/8865) ·
[#8736](https://github.com/aws-powertools/powertools-lambda-python/pull/8736) ·
[#1854](https://github.com/doobidoo/mcp-memory-service/pull/1854) ·
[#1798](https://github.com/doobidoo/mcp-memory-service/pull/1798) ·
[#1769](https://github.com/doobidoo/mcp-memory-service/pull/1769) ·
[#1428](https://github.com/itsOmidKarami/kraft/pull/1428) ·
[#63](https://github.com/layer8labs8/ci-agent-audit/pull/63) ·
[#12](https://github.com/aplicy-com/guarded-trader/pull/12) ·
[#146](https://github.com/hivegate-ai/hivegate/pull/146) ·
[#649](https://github.com/Cygnux-Labs/Tracekit/pull/649) ·
[#9](https://github.com/saloni-garg/AgentLab/pull/9) ·
[#5](https://github.com/saloni-garg/AgentLab/pull/5) ·
[#42](https://github.com/tokibito/django-tasks-cloud-tasks/pull/42) ·
[#36](https://github.com/tokibito/django-tasks-cloud-tasks/pull/36) ·
[#260](https://github.com/MysterionRise/pubchem-finder/pull/260)

## How I work as a maintainer

- **Triage with a reproducible story** — minimal repro, expected vs actual, and the smallest useful test.
- **Small, reviewable changes** — one concern per PR, with a clear before/after and a link to the issue.
- **Docs that match behavior** — update the guide, API reference, and examples in the same change when semantics change.
- **CI as evidence** — add or update checks for the failure mode, including the weird cases (empty input, missing env, cancelled jobs, stale state).
- **Respect the project's conventions** — follow its style, release process, and community norms; credit collaborators and linked issues.

## Builds I'd be glad to maintain

| Project | What it is |
| --- | --- |
| **[TalentIQ AI Assistant](https://github.com/coughlmao/TalentIQ-AI-Assistant-LangGraph-FastAPI)** | FastAPI + LangGraph + Gemini backend with intent routing, RAG, tool execution, SSE streaming, and LangSmith tracing. |
| **[AgentLab](https://github.com/coughlmao/AgentLab)** (with Saloni) | A reproducible lab for multi-agent LLM scaling: experiments, calibration gates, replay, and auditable analyses. |
| **[Talent IQ Interview Platform](https://github.com/coughlmao/MERN-Interview-Platform-talent-IQ)** | Real-time video, chat, and collaborative Monaco coding sessions with automated code execution. |

Also: [MERN Chat](https://github.com/coughlmao/MERN-Chat-Application) (real-time chat/video),
[Web3 HackOn](https://github.com/coughlmao/Web3-HackOn) (crowdfunding dApp),
[BaroBuddy](https://github.com/coughlmao/BaroBuddy) (sensor simulation and detection).

## Experience

**Software Developer (Intern)** — Fincyn Ltd · London, UK (Remote) · Jan 2025 – Jun 2025

- Co-developed a NestJS service that extracts and processes Gmail form submissions into structured data.
- Co-built a document processing pipeline that converts uploads to PDFs and extracts structured fields with regex and ML models.
- Built real-time location tracking with the Geolocation API, Leaflet, and OpenStreetMap.

## Education & achievements

**Bachelor of Computer Applications** — CMS College of Science and Commerce, Coimbatore · May 2025 · CGPA 8.55/10

Coursework: Data Structures, Computer System Architecture, Cloud Security, Software Engineering

- **Hacktoberfest 2026** — Completionist and Completionist++ (Oct 2026)
- **CyberCrews Hacker-Academy Mega Hackathon** — 1st Prize, team member (May 2023)
- **Become a Full-Stack Web Developer (MERN)** — LinkedIn Learning (Jan 2024)

## Toolbox

| Area | Tools |
| --- | --- |
| Languages | Python, TypeScript, JavaScript, SQL |
| AI & agents | LangGraph, LangChain, LangSmith, RAG, embeddings, structured outputs, evaluation, guardrails, prompt engineering |
| Backend | FastAPI, Node.js, Express, NestJS, REST, OpenAPI, SSE |
| Frontend | React, TypeScript, Monaco Editor, Tailwind CSS |
| Data | MongoDB, PostgreSQL, Redis, ChromaDB |
| Shipping | Docker, GitHub Actions, pytest, Vitest |

## Get in touch

Open to maintainer and maintainer-track roles, plus collaboration on existing
projects. [Email](mailto:anandm.mohit@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/mohit-anand-560698231) ·
[Portfolio](https://coughlmao.github.io/Portfolio-Website) ·
[GitHub](https://github.com/coughlmao)
