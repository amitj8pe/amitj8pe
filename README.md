# Amit Jadhav

**Technology Leader | Applied AI & Agentic AI | Technical Product & Program Management**

San Francisco Bay Area, California

I bring 15+ years of technology experience across enterprise engineering, digital payments, platform reliability, SRE and technical product management, including more than a decade at Visa / CyberSource. My focus is translating AI capabilities into practical applications and enterprise solutions.

## Featured project — FoodPrice AI

[![Launch live demo](https://img.shields.io/badge/Launch-Live_AI_Agent-16803C?style=for-the-badge)](https://amitaiagents.onrender.com/)
[![Source code](https://img.shields.io/badge/GitHub-Source_Code-24292f?style=for-the-badge&logo=github)](https://github.com/amitj8pe/AIAgentRepo/tree/main/FoodPriceAI)

A publicly deployed, location-aware AI application that researches restaurant menu prices and compares nearby pickup options.

**Try it:** Search for "large cheese pizza" or "chicken biryani" using a US ZIP code and a five-mile radius.

### Engineering highlights

- OpenAI Responses API for natural-language intent extraction and live web research.
- Google Places and Geocoding APIs for restaurant discovery and location resolution.
- Deterministic geographic filtering, portion grouping, budget filtering and price ranking.
- Source-linked menu research, concurrent provider calls and modular provider interfaces.
- FastAPI REST backend, browser interface, offline regression tests and cloud deployment on Render.

### Architecture

```mermaid
flowchart TD
    A[Browser UI] --> B[FastAPI / Uvicorn]
    B --> C[Agent orchestration]
    C --> D[OpenAI intent extraction]
    C --> E[Google Geocoding and Places]
    D --> F[OpenAI web menu research]
    E --> F
    F --> G[Source checks and Python ranking]
    G --> H[Comparable prices and merchant links]
```

**Stack:** Python · OpenAI · FastAPI · Pydantic · AsyncIO · Google Maps APIs · HTML/CSS/JavaScript · Pytest · GitHub · Render

**Design principle:** Separate probabilistic AI research from deterministic business rules, with source attribution and explicit handling of incomplete data.

This is a functional educational prototype, not a production marketplace. Published pickup prices may change; coverage is limited to researched candidates. No automatic ordering or payments.

## AI engineering portfolio

| Project | Focus |
| --- | --- |
| [FoodPrice AI](https://github.com/amitj8pe/AIAgentRepo/tree/main/FoodPriceAI) | Applied LLM integration, web research, API engineering and cloud deployment |
| [Generative AI engineering labs](https://github.com/amitj8pe/genai) | Hands-on Python, LLM integration and agentic workflow experimentation |

## Technical and leadership focus

- **Applied AI:** LLM integration, prompt engineering, tool calling; exploring LangGraph, RAG, MCP and AI observability.
- **Engineering:** REST APIs, asynchronous processing, distributed systems, platform engineering and reliability.
- **Enterprise leadership:** Technical product and program management, merchant acceptance, digital payments, SRE, incident governance and strategic client engagement.

## Next areas of exploration

Enterprise AI agents for incident triage, knowledge retrieval, workflow automation and MCP-based system integration, with an emphasis on evaluation, observability, security and cost controls.

---

[Live AI application](https://amitaiagents.onrender.com/) · [AI agent repository](https://github.com/amitj8pe/AIAgentRepo) · [GenAI labs](https://github.com/amitj8pe/genai)
