# 🏛️ The-Architect-Council: Evolving Multi-Agent Artificial Intelligence
**A multi-agentic orchestration engine for rigorous technical debate and cognitive agent evolution.**

---

## 📖 Table of Contents
- [🧐 Overview](#-overview)
- [🎯 The Problem: Static AI Bias](#-the-problem-static-ai-bias)
- [✨ Key Features](#-key-features)
- [🛠 Tech Stack](#-tech-stack)
- [🏗 Architecture & Workflow](#-architecture--workflow)
- [🧬 The SCOPE Mirror (Evolution Engine)](#-the-scope-mirror-evolution-engine)
- [🚀 Getting Started](#-getting-started)
- [💡 Usage](#-usage)
- [🗺 Roadmap](#-roadmap)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)
- [✉️ Contact](#-contact)

---

## 🧐 Overview
**The Architect's Council** is not just a chatbot; it is a **simulation environment** for technical decision-making. It solves the "single-model bias" by forcing multiple LLM agents into a competitive arena where they must defend their architectural choices against peer critique and real-world market data.

As you use the system, the agents **evolve**. They gain "XP" and refine their core ideologies (DNA) based on the outcomes of their debates, creating a personalized, increasingly expert "Council of Advisors" for your specific technical domain.

---

## 🎯 The Problem: Static AI Bias
Most AI-driven project planners suffer from "Hallucination by Default"—they provide a single, optimistic plan without considering edge cases, market gaps, or technical debt.
- **Echo Chambers**: LLMs often agree with the user too quickly.
- **Outdated Data**: Static prompts don't account for real-time market shifts.
- **No Memory**: Agents forget past mistakes across different projects.

**The Solution**: A multi-tiered, adversarial orchestration where every claim must be backed by a URL and every pitch is scrutinized by three other specialized perspectives.

---

## ✨ Key Features

### 🛡️ Tier 1: The Adversarial Arena
Four agents with distinct "DNA" research independently using the **Tavily API**:
- **APEX (The Visionary)**: Focuses on technical moonshots and frontier architectures.
- **FOX (The Strategist)**: Hunts for asymmetric market advantages and "unsexy" distribution edges.
- **ANCHOR (The Realist)**: Maps constraints, identifies hidden assumptions, and demands falsifiability.
- **LEDGER (The CFO)**: Analyzes unit economics, TAM, and the path to sustainable revenue.

### 📈 Tier 2: Real-World Scaling
Once a "Gap Card" is selected, Tier 2 agents transform the idea into a production-ready blueprint:
- **Protocol Scout**: Identifies technical standards and existing competitors.
- **Guardrail**: Focuses on security, compliance, and risk mitigation.
- **Visionary**: Projects the 5-year roadmap and ecosystem impact.
- **User Zero**: Simulates the perspective of the first adopter to identify friction points.

### 🧬 SCOPE Mirror (Cognitive Evolution)
Using a custom **Ideology Merging** algorithm, the system performs a "Post-Mortem" after each session.
- **Ideology Updates**: Agents' base prompts are permanently updated with new "strategic guardrails" derived from their performance.
- **Reasoning Bank**: A persistent JSON store that acts as the council's "collective memory," informing future project intakes.

---

## 🛠 Tech Stack
| Category | Tools | Rationale |
| :--- | :--- | :--- |
| **Backend** | **FastAPI** | High-performance asynchronous execution for parallel agent calls. |
| **Orchestration** | **Pydantic** | Schema-driven reliability for unstable LLM JSON outputs. |
| **LLM (Local)** | **Ollama (phi3.5:latest)** | Privacy and rapid iteration without token costs. |
| **LLM (Cloud)** | **Gemini 2.0 Flash** | High-context fallback for complex cross-agent reasoning. |
| **Research** | **Tavily / Exa** | Grounding AI claims in real-world, real-time web evidence. |
| **Persistence** | **SQLAlchemy/SQLite** | Structured "DNA Vault" to track versioned agent ideologies. |

---

## 🏗 Architecture & Workflow

```mermaid
graph TD
    A[User Prompt] --> B[Protocol Scout]
    B --> C[Tier 1: Arena]
    subgraph "Tier 1: Blind Pitching"
        C1[Apex] --- C2[Fox]
        C3[Anchor] --- C4[Ledger]
    end
    C --> D[Director's Gate]
    D --> E[Tier 2: Scaling]
    E --> F[Blueprint Generation]
    F --> G[SCOPE Mirror]
    G --> H[DNA Evolution & XP Gain]
```

---

## 🧬 The SCOPE Mirror (Evolution Engine)

The heart of the project is the **Mirror Service**. After a session completes, a `MirrorJudge` (high-context LLM) reviews the entire debate transcript. It identifies "ideological drift" or "missed lessons."
If an agent performed exceptionally well (or poorly), the judge generates a **Strategic Update**. This update is then merged into the agent's persistent `ideology` field in the database, effectively "training" the agent for future sessions without fine-tuning.

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.10+**
- **Ollama**: Download from [ollama.com](https://ollama.com).
- **Required Models**:
    ```bash
    ollama pull phi3.5
    ollama pull nomic-embed-text
    ```

### Installation
1. Clone the repo:
   ```bash
   git clone https://github.com/YourUsername/architect-council.git
   cd architect-council
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Setup Environment
1. Copy `.env.example`:
   ```bash
   cp .env.example .env
   ```
2. Add your **TAVILY_API_KEY**.
3. (Optional) Add your **GEMINI_API_KEY** for high-context evolution features.

### Run
```bash
python main.py
```
Access the dashboard at `http://localhost:8080`.

---

## 💡 Usage
1. **Intake**: Provide a technical concept.
2. **Debate**: View real-time logs in the **Auxiliary Panel**.
3. **Commit**: Select a winner to generate a 2,000+ word blueprint.
4. **Q&A**: Ask follow-up questions to the "CEO" for deployment roadmaps.
5. **Vault**: Visit the DNA Vault to see "Before vs After" ideology shifts.

---

## 🗺 Roadmap
- [x] **v1.0**: Core Tier 1/2 Orchestration.
- [x] **v1.1**: SCOPE Mirror & DNA Evolution engine.
- [x] **v1.2**: Professional Dashboard & Persistent Logs.
- [ ] **v1.3**: Multi-modal PDF intake (Scout scans papers).
- [ ] **v2.0**: Decentralized agent communication (Agent to Agent).

---

## 📜 License
MIT License. See [LICENSE](LICENSE) for details.

---

## ✉️ Contact
**Vijay Gottipati** - [GitHub](https://github.com/YourUsername) - email@example.com
