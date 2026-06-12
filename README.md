# Multi-Agent Company Intelligence System using LangGraph

A lightweight Agentic AI application built with LangGraph demonstrating multi-agent collaboration, shared memory, and workflow orchestration.

---

## Project Overview

This project simulates a company intelligence workflow using multiple AI agents working together through a shared state.

The system demonstrates:

- Multi-Agent Architecture
- Agent Collaboration
- Shared Memory
- LangGraph Orchestration
- Sequential Task Execution

---

## Architecture

User Input
↓
Data Collector Agent
↓
Shared State
↓
Analyst Agent
↓
Final Intelligence Report

---

## Agents

### Data Collector Agent

Responsibilities:

- Gather company information
- Generate structured company profile
- Pass data to downstream agents

### Analyst Agent

Responsibilities:

- Analyze collected data
- Identify opportunities
- Generate executive summary
- Produce final intelligence report

---

## Tech Stack

- Python
- LangGraph
- LangChain Concepts
- Agentic AI
- State Management

---

## Shared State

```python
class AgentState(TypedDict):
    company: str
    raw_data: str
    analysis: str
```

The shared state enables communication and memory between agents.

---

## Workflow

```python
collector → analyst → END
```

Implemented using LangGraph's StateGraph.

---

## Example Output

```text
Executive Summary:
OpenAI is a major player in the AI industry.

Key Opportunities:
- Enterprise AI Expansion
- Strategic Partnerships
- Developer Ecosystem Growth
```

---

## Future Improvements

- OpenAI / Claude Integration
- Tavily Search Tool
- Web Retrieval Agent
- RAG Integration
- Multi-Agent Routing
- Human-in-the-Loop Approval
- Persistent Memory
- FastAPI Deployment

---

## Learning Objectives

This project demonstrates:

- Agentic AI Design
- Multi-Agent Collaboration
- Shared Memory Systems
- LangGraph Orchestration
- Workflow Automation

---

## Author

Dhruv Sharma

AI/ML Engineer

GitHub:
https://github.com/Dhruvsharma132
