# Chapter 3: Tool

Welcome back! In [Chapter 1: Agent](01_agent_.md), we met the **Agent**, our specialized worker, and in [Chapter 2: Model (LLM)](02_model__llm__.md), we explored the **Model (LLM)**, the Agent's brain that provides intelligence and understanding.

Now, consider this: An Agent, even with a powerful brain (LLM), primarily works with *text*. How does it actually *do* things in the real world? How does it search the internet, fetch real-time data, send an email, or interact with a database?

This is where the concept of a **Tool** comes in.

## What is a Tool?

Think of **Tools** as the **hands** or **external capabilities** that an Agent can use. They are functions or APIs that allow the Agent to perform specific actions outside of just reading information or generating text using its [Model (LLM)](02_model__llm__.md).

Tools are like specialized gadgets or utilities that an Agent can pick up and use when needed.

For example:

*   An Agent might need a **`google_search`** Tool to find current information online.
*   A "Find Job" Agent might need a **`job`** Tool that knows how to query a specific job listing website API.
*   A "Travel Planner" Agent might need a **`book_hotel`** Tool to actually make a reservation.

Tools extend the Agent's abilities, allowing it to access real-time data, perform calculations, interact with other systems, and much more.

## How Agents Use Tools

The brilliance of Agents using [Models (LLMs)](02_model__llm__.md) with Tools lies in the fact that the **[Model (LLM)](02_model__llm__.md) decides *when* and *how* to use a Tool**, based on the Agent's `instruction` and the user's input.

The Agent doesn't rigidly follow a script like "if input contains 'search', use `google_search`." Instead, the [Model (LLM)](02_model__llm__.md), given the user's request and the list of available Tools the Agent has, figures out which Tool is relevant and what information (arguments) to provide to it.

## Example: The Find Job Agent and its 'job' Tool

Let's look at the `find_jobs_agent` again from the project's examples (`agents/find_jobs_agent/agent.py`). This Agent is designed to help you find remote jobs. How does it actually *find* the jobs? It uses a custom **Tool** named `job`.

First, let's look at the code that defines this Tool. It's just a standard Python function:

```python
# Inside agents/find_jobs_agent/agent.py

import requests # Used to make web requests

def job(skill: str):
    """Fetches remote job listings based on skill."""
    url = f"https://jobicy.com/api/v2/remote-jobs?tag={skill}&count=10"
    try:
        response = requests.get(url)
        response.raise_for_status() # Check for errors
        data = response.json()
        # print("Response :", data) # Optional: see raw response
        return data # Return the job data
    except Exception as err:
        print("Error fetching jobs:", err)
        return None

# ... rest of the agent definition ...
```

This function `job` is our **Tool**. It takes one input, `skill` (like "python"), and uses the `requests` library to call a remote API (`jobicy.com`). It fetches the job data and returns it. This function performs an action *outside* of the LLM – it interacts with an external website.

Now, how does the Agent get access to this Tool? When the `LlmAgent` is defined, we pass this function in the `tools` list:

```python
# Inside agents/find_jobs_agent/agent.py

# ... job tool function defined above ...

instruction_prompt = """
    You're an intelligent job-matching assistant...
    Use the job tool to fetch job data...
    # ... instructions on formatting ...
"""

root_agent = LlmAgent(
    # ... model and name definition ...
    instruction=instruction_prompt,
    tools=[job] # <--- The Agent is given the 'job' function as a tool
)

# ... session and runner setup ...
```

By listing `job` in the `tools` list, we are telling this `job_agent` that the `job` function is one of the capabilities it has access to. The Agent, leveraging its [Model (LLM)](02_model__llm__.md), is now aware that it can "call" this `job` Tool.

Notice also that the Agent's `instruction_prompt` *mentions* the `job` tool ("Use the job tool to fetch job data..."). While the [Model (LLM)](02_model__llm__.md) can often infer tool usage, explicitly mentioning available tools and their purpose in the instruction helps guide the [Model (LLM)](02_model__llm__.md) effectively.

## How Tools Work (Behind the Scenes)

Let's trace the simplified flow when you ask the `find_jobs_agent` for jobs:

```mermaid
sequenceDiagram
    User->>+Runner: Provides Input (e.g., "Find me some Python jobs")
    Runner->>+Find Job Agent: Passes input message
    Find Job Agent->>Find Job Agent: Reads Instruction ("You're a job-matching assistant...")
    Find Job Agent->>+Model (LLM): Sends Prompt (Input + Instruction + Available Tools [job])
    Note over Model (LLM): Model analyzes request, instruction, and available tools. Determines 'job' tool is needed.
    Model (LLM)-->>-Find Job Agent: Responds with Action (Use 'job' tool with argument: skill="Python")
    Find Job Agent->>+Tool (job function): Calls the 'job' function with "Python"
    Tool (job function)->>+External API: Makes HTTP request to jobicy.com
    External API-->>-Tool (job function): Returns job data (JSON)
    Tool (job function)-->>-Find Job Agent: Returns job data to Agent
    Find Job Agent->>+Model (LLM): Sends Prompt (Job Data + Summarization Instruction)
    Note over Model (LLM): Model reads job data, generates summary based on instruction.
    Model (LLM)-->>-Find Job Agent: Provides summarized job listings text
    Find Job Agent-->>-Runner: Returns final summarized output
    Runner-->>-User: Displays output
```

In this flow:

1.  The **User** gives input to the **[Runner](04_runner_.md)**.
2.  The **[Runner](04_runner_.md)** sends the input to the **Find Job Agent**.
3.  The **Find Job Agent** considers its instructions and the user's input.
4.  It sends this context, crucially including the *list of available Tools* (`job`), to its configured **[Model (LLM)](02_model__llm__.md)**.
5.  The **[Model (LLM)](02_model__llm__.md)** processes everything. It understands you want jobs related to "Python" and sees that the `job` Tool exists and can find jobs based on a `skill`. It intelligently decides to use the `job` Tool and identifies "Python" as the `skill` argument.
6.  The **[Model (LLM)](02_model__llm__.md)** sends a structured response back to the Agent, indicating which Tool to call (`job`) and with what arguments (`skill="Python"`).
7.  The **Find Job Agent** receives this instruction and executes the actual Python `job("Python")` function.
8.  The `job` function runs, makes the external API call, gets the data, and returns it to the Agent.
9.  The Agent now has the raw job data. It sends this data back to the **[Model (LLM)](02_model__llm__.md)**, along with another prompt asking the [Model (LLM)](02_model__llm__.md) to *summarize* this data according to the Agent's instructions (e.g., extract Title, Company, etc.).
10. The **[Model (LLM)](02_model__llm__.md)** generates the summary text.
11. The Agent receives the summary and returns it to the **[Runner](04_runner_.md)**.
12. The **[Runner](04_runner_.md)** delivers the final summarized output to the **User**.

This process, often called "Tool Use" or "Function Calling," is a powerful pattern where the [Model (LLM)](02_model__llm__.md) orchestrates external actions by instructing the Agent to call specific functions (Tools).

## Types of Tools

In this project and ADK, you'll encounter:

*   **Built-in Tools:** Provided by the ADK or integrated libraries, like `google_search`. These are often ready to use by simply listing them in the Agent's `tools`.
*   **Custom Tools:** Python functions you write yourself to interact with your own systems, APIs, databases, etc., like the `job` function example. You define these functions and pass them to the Agent. You can also wrap functions using `FunctionTool` for more configuration if needed, as seen in the `human_in_loop_agent` example (`agents/human_in_loop_agent/agent.py`).

The flexibility to define your own Custom Tools is key to building Agents that can interact with *your* specific data and systems.

## In Summary

**Tools** are essential for giving Agents the ability to act on information and interact with the world outside of the [Model (LLM)](02_model__llm__.md)'s text generation. They are defined as functions that perform specific tasks (like searching, fetching data, or calling an API). The **Agent**, guided by its **[Model (LLM)](02_model__llm__.md)** and **instruction**, intelligently decides which Tool to use and what inputs to give it. By adding Tools to your Agents, you enable them to go beyond simple conversation and become truly capable assistants.

We now understand the Agent (the worker), the Model (the brain), and the Tool (the hands). The next piece is the **Runner**, which puts all these components into action and manages the conversation flow.

[Next Chapter: Runner](04_runner_.md)

---