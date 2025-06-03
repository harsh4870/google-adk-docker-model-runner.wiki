# Chapter 1: Agent

Welcome to the Google ADK Docker Model Runner tutorial! This project helps you build and run intelligent AI systems powered by Google ADK and Docker. We'll start our journey by understanding the most fundamental building block: the **Agent**.

Imagine you want to build an application that can help someone find a remote job based on a specific skill, like "Python". This task involves several steps: understanding what the user is looking for, searching for job listings, processing the results, and presenting them in a helpful way. How do we organize these steps into a coherent program?

This is where the **Agent** comes in.

## What is an Agent?

Think of an **Agent** as a specialized worker or an expert in a team. Each agent is designed to handle a *specific task*. In our job-finding example, you might have an agent whose job is *only* to search job boards for listings. Another agent might be an expert at summarizing complex information.

In the context of this project and the Google Application Development Kit (ADK), an Agent is the core component that:

1.  **Takes Input:** It receives information, often from a user query (like "find Python jobs") or from another agent.
2.  **Processes Information:** It uses its instructions and potentially other tools or models to perform its task. This often involves using a Large Language Model ([LLM](02_model__llm__.md)).
3.  **Interacts with [Tools](03_tool_.md):** Agents can use specific [Tools](03_tool_.md) to perform actions in the real world or access external data, like searching the internet or querying a database.
4.  **Produces Output:** It generates a result based on its processing, which could be the final answer for the user or input for another agent.

You can think of different Agents as having different **roles** in a system, like roles in a company: a "Researcher" Agent, a "Summarizer" Agent, a "Planner" Agent, etc.

This project's `README.md` mentions several example agents, each built for a different purpose:

| Agent Example          | Role/Task                                     |
| :--------------------- | :-------------------------------------------- |
| Find job agent         | Summarizes job listings based on user input   |
| Google search agent    | Performs web search and summarizes results    |
| Human in loop agent    | Integrates human decisions into a workflow    |
| Loop agent             | Repeats a task until a condition is met       |
| Parallel agent         | Runs tasks simultaneously                     |
| Sequential agent       | Runs tasks one after another                  |

These examples show how different agents can be specialized workers for various tasks.

## How Agents are Defined (Simplified)

Let's look at how a simple agent is defined in the code provided in this repository. We'll use the `google_search_agent` as an example because it's quite straightforward.

Look at the file `agents/google_search_agent/agent.py`. You'll see something like this:

```python
from google.adk.agents import Agent
from google.adk.tools import google_search

GEMINI_MODEL="gemini-2.0-flash" # We'll talk about Models later

instruction_prompt = """
    You are a research-savvy news assistant tasked with delivering concise updates on any topic the user provides.
    Use Google Search to gather the latest and most relevant information...
""" # The agent's job description

root_agent = Agent(
    name="news_agent",
    model=GEMINI_MODEL,
    description="Google search and provide a summary on topic",
    instruction=instruction_prompt,
    tools=[google_search] # The tools this agent can use
)
```

This code defines an `Agent` named `"news_agent"`.

*   `name` and `description`: These help identify what the agent does.
*   `model`: This specifies the AI model (like an [LLM](02_model__llm__.md)) that the agent will use for processing. We'll cover [Models (LLMs)](02_model__llm__.md) in the next chapter.
*   `instruction`: This is the crucial part! It tells the agent *how* to behave and what its goals are. It's like giving the "News Researcher" expert their specific instructions.
*   `tools`: This lists the [Tools](03_tool_.md) the agent has access to. In this case, it can use `google_search` to perform web searches. We'll learn more about [Tools](03_tool_.md) in a later chapter.

When you interact with this agent, for example, by giving the prompt "`Share details about docker model runner features release`" (as shown in the README), the agent uses its `instruction` and its `google_search` [Tool](03_tool_.md) to find and summarize relevant information.

Here's another simple example from `agents/find_jobs_agent/agent.py`:

```python
from google.adk.agents import LlmAgent
# ... other imports and the 'job' tool function ...

instruction_prompt = """
    You're an intelligent job-matching assistant designed to help users find relevant job listings based on the skills they provide.
    Use the job tool to fetch job data...
    For each relevant job found, extract and present key details...
""" # The agent's instructions

root_agent = LlmAgent(
    model=LiteLlm( # This agent uses a specific model configuration
        model="hosted_vllm/ai/llama3.2:1B-Q8_0",
        api_base="http://localhost:12434/engines/llama.cpp/v1"
    ),
    name="job_agent",
    description=("Agent to answer on job findings"),
    instruction=instruction_prompt,
    tools=[job] # This agent uses a custom 'job' tool
)
```

This agent, `LlmAgent`, is a common type of `Agent` specifically designed to work with Large Language Models ([LLMs](02_model__llm__.md)). Its definition is very similar, highlighting the `name`, `description`, `instruction`, the `model` it uses, and the `tools` it has. It's specialized in finding jobs using a custom `job` tool.

## How an Agent Works (Behind the Scenes)

Let's visualize a very simplified flow when a user interacts with a single agent like the `news_agent`.

```mermaid
sequenceDiagram
    User->>+Runner: Provides Input (e.g., "Latest Docker news?")
    Runner->>+News Agent: Passes input message
    News Agent->>News Agent: Reads Instruction ("You are a news assistant...")
    News Agent->>+Model (LLM): Asks how to respond using input + instruction
    Model (LLM)-->>-News Agent: Suggests using google_search tool
    News Agent->>+Tool (google_search): Executes search with query ("Latest Docker news")
    Tool (google_search)-->>-News Agent: Returns search results
    News Agent->>+Model (LLM): Asks to summarize results based on instruction
    Model (LLM)-->>-News Agent: Provides summary
    News Agent-->>-Runner: Returns summarized output
    Runner-->>-User: Displays output
```

In this simplified diagram:

1.  The **User** gives input to the **[Runner](04_runner_.md)** (which we'll cover in Chapter 4).
2.  The **[Runner](04_runner_.md)** passes this input to the main **News Agent**.
3.  The **News Agent** considers the user's input and its own `instruction`.
4.  It consults the **[Model (LLM)](02_model__llm__.md)** (like Gemini in this case) to figure out the best course of action based on its instructions.
5.  The **[Model (LLM)](02_model__llm__.md)**, guided by the agent's instructions and available [Tools](03_tool_.md), decides that a search is needed and tells the Agent to use the `google_search` [Tool](03_tool_.md).
6.  The **News Agent** uses the `google_search` **[Tool](03_tool_.md)** to perform the web search.
7.  The **[Tool](03_tool_.md)** returns the search results to the **News Agent**.
8.  The **News Agent** then sends the results back to the **[Model (LLM)](02_model__llm__.md)**, asking it to summarize them according to the `instruction`.
9.  The **[Model (LLM)](02_model__llm__.md)** provides the summary.
10. The **News Agent** returns the final summary to the **[Runner](04_runner_.md)**.
11. The **[Runner](04_runner_.md)** delivers the final output to the **User**.

This flow highlights that an Agent acts as the orchestrator for its specific task, using the intelligence of an [LLM](02_model__llm__.md) and the capabilities of [Tools](03_tool_.md).

## In Summary

The **Agent** is your fundamental building block in ADK for creating intelligent applications. Each Agent is a specialized worker with a defined task, instructions, access to a [Model (LLM)](02_model__llm__.md) for processing, and the ability to use [Tools](03_tool_.md). By defining different Agents, you break down complex problems into manageable parts, just like assigning roles in a team.

Now that we understand the basic unit of work, let's look at the intelligence engine that often powers these agents: the [Model (LLM)](02_model__llm__.md).

[Next Chapter: Model (LLM)](02_model__llm__.md)

---