# Hi, I'm Nithin 👋

I build open-source tooling for **agentic AI systems** — the infrastructure layer that makes AI agents more reliable, testable, and production-ready.

Currently based in Bengaluru 🇮🇳 | Open to AI/ML engineering roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/nithin-r-385943188)
[![PyPI](https://img.shields.io/badge/PyPI-3775A9?style=flat&logo=pypi&logoColor=white)](https://pypi.org/user/Nithin_1808)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:nithinr1808@gmail.com)

---

## 🔧 What I build

I focus on the gap between **prototype agents and production agents** — fault tolerance, search-based reasoning, and testing infrastructure for LLM-powered systems.

---

## 📦 Published Packages

### [`agentchaos-tools`](https://github.com/NithiN-1808/agentchaos) — Chaos testing for agentic AI
[![PyPI version](https://badge.fury.io/py/agentchaos-tools.svg)](https://pypi.org/project/agentchaos-tools/)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

Fault injection hooks for [`openai-agents-python`](https://github.com/openai/openai-agents-python). Simulate tool failures, latency spikes, and corrupted outputs to verify your agent handles real-world conditions gracefully.

```python
from agentchaos import FaultInjectionHooks, ToolFault, FaultType

hooks = FaultInjectionHooks(
    faults=[
        ToolFault(tool_name="web_search", fault_type=FaultType.EXCEPTION, rate=0.5),
        ToolFault(tool_name="calculator", fault_type=FaultType.LATENCY, latency_seconds=2.0),
    ],
    seed=42,
)
result = await Runner.run(agent, "Search for something", hooks=hooks)
hooks.report()
# agentchaos report — 1 fault(s) triggered:
#   1. [EXCEPTION] tool='web_search'
```

```bash
pip install agentchaos-tools
```

---

### [`smolagents-lats`](https://github.com/NithiN-1808/smolagents-lats) — Tree search reasoning for smolagents
[![PyPI version](https://badge.fury.io/py/smolagents-lats.svg)](https://pypi.org/project/smolagents-lats/)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

Implementation of [LATS (Language Agent Tree Search)](https://arxiv.org/abs/2310.04406) for HuggingFace's `smolagents`. Replaces the linear ReAct loop with a UCT-guided search tree — agents expand branches, score them, and reflect on failed paths before backtracking.

```python
from smolagents_lats import LATSAgent

agent = LATSAgent(tools=[], model=model, n_branches=3, max_depth=4)
result = agent.run("What is the 10th Fibonacci number?")
```

```bash
pip install smolagents-lats
```

---

## 🛠 Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**AI / Agents:** openai-agents-python · smolagents · crewAI · strands-agents · LangGraph  
**Testing & Reliability:** chaos engineering · fault injection · pytest  
**Concepts:** ReAct · LATS · MCTS · multi-agent systems · RAG

---

## 📊 GitHub Stats
 
<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=NithiN-1808&show_icons=true&hide_border=true&count_private=true&theme=default" height="150"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=NithiN-1808&layout=compact&hide_border=true&theme=default&hide=jupyter%20notebook" height="150"/>
</p>
 
---

## 🤝 Let's connect

I'm actively building in the agentic AI space and always open to interesting conversations, collaborations, or opportunities.

📬 [nithinr1808@gmail.com] · [LinkedIn](https://linkedin.com/in/nithin-r-385943188)
