# Tutorial: google-adk-docker-model-runner

This project showcases how to build sophisticated **AI agents** using the Google Application Development Kit (ADK) and Docker model runners.
Each agent is like a *specialized worker* that can use a **Large Language Model (LLM)** for understanding and generating text, and leverage **Tools** for external actions.
The **Runner** acts as an execution engine, orchestrating the flow of agents, especially when combined using **Agent Composition** methods like sequential or parallel execution.
A **Session** maintains the conversation state and shared memory between agents throughout an interaction.


## Visual Overview

```mermaid
flowchart TD
    A0["Agent
"]
    A1["Model (LLM)
"]
    A2["Tool
"]
    A3["Runner
"]
    A4["Session
"]
    A5["Agent Composition (Sequential, Parallel, Loop)
"]
    A0 -- "Uses LLM" --> A1
    A0 -- "Uses Tool" --> A2
    A3 -- "Runs Agent" --> A0
    A3 -- "Uses Session" --> A4
    A5 -- "Contains Agents" --> A0
    A3 -- "Orchestrates Composition" --> A5
```

## Chapters

1. [Agent
](01_agent_.md)
2. [Model (LLM)
](02_model__llm__.md)
3. [Tool
](03_tool_.md)
4. [Runner
](04_runner_.md)
5. [Session
](05_session_.md)
6. [Agent Composition (Sequential, Parallel, Loop)
](06_agent_composition__sequential__parallel__loop__.md)

---