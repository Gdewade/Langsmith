# LangSmith – LLM & Agent Observability with LangChain and LangGraph

## Overview

This project demonstrates the integration of **LangSmith with LangChain and LangGraph** to trace, monitor, debug, and evaluate LLM-powered applications and AI agent workflows.

LangSmith provides observability into application execution, helping developers understand LLM calls, chain execution, graph workflows, tool interactions, and agent decision-making.

The project includes practical experiments with LangChain and LangGraph to understand how LangSmith tracks and analyzes LLM applications.

## Key Features

- **Tracing:** Tracks LLM calls, chains, tools, and LangGraph node executions.
- **Monitoring:** Observes application execution, latency, and performance.
- **Alerting:** Helps identify errors and performance issues.
- **Evaluation:** Evaluates the quality, accuracy, and reliability of LLM responses.
- **Prompt Experimentation:** Tests and compares different prompt versions.
- **Feedback & Analytics:** Collects feedback and analyzes application performance.
- **Collaboration:** Supports sharing traces, datasets, and evaluation results.

## Technologies Used

- Python
- LangChain
- LangGraph
- LangSmith
- OpenAI API
- Python-dotenv
- Virtual Environment (venv)

##  Project Structure

```text
Langsmith/
│
├── 1_simple_llm_call.py
├── 2_langchain_tracing.py
├── 3_langgraph_tracing.py
├── .env
├── .gitignore
└── README.md
```

*Note: Update the filenames above according to your actual project files.*

## Installation & Setup

### 1. Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Langsmith
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

### 3. Activate Virtual Environment

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / WSL:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install langchain langchain-openai langgraph langsmith python-dotenv
```

### 5. Configure Environment Variables

Create a `.env` file in the project directory.

```env
OPENAI_API_KEY=your_openai_api_key

LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=LangChain-LangGraph-Experiments
```

Never upload API keys or `.env` files to GitHub.

## LangSmith Integration

### LangChain
- Trace LLM calls and chain execution.
- Monitor prompts and generated responses.
- Debug execution errors.
- Analyze application performance.

### LangGraph
- Trace graph execution and node transitions.
- Monitor agent workflows.
- Debug state updates and conditional routing.
- Observe tool calls and multi-step agent execution.

## LangSmith Capabilities Explored

| Feature | Purpose |
|---|---|
| Tracing | Track execution steps |
| Monitoring | Observe application performance |
| Alerting | Identify application issues |
| Evaluation | Measure output quality |
| Prompt Experimentation | Compare prompt versions |
| Feedback & Analytics | Analyze user feedback and results |
| Collaboration | Share experiments and traces |

##  Learning Outcomes

- Integrated LangSmith with LangChain applications.
- Explored tracing of LangGraph workflows.
- Understood LLM observability and debugging.
- Learned prompt experimentation and evaluation.
- Explored monitoring and performance analysis of AI applications.

## Author

**Gayatri Bhau Dewade**

- GitHub: https://github.com/Gdewade
- LinkedIn: https://www.linkedin.com/in/gayatri-dewade-621041344/
- Portfolio: https://gdewade.github.io/Portfolio/

---

⭐ Exploring the world of LLM observability, LangChain, and LangGraph!
