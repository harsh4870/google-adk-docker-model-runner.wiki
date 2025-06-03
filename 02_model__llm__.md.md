# Chapter 2: Model (LLM)

Welcome back! In [Chapter 1: Agent](01_agent_.md), we learned that an **Agent** is like a specialized worker responsible for a specific task in our AI system. We saw how an Agent takes input, follows instructions, uses [Tools](03_tool_.md), and produces output.

But where does the Agent get its *intelligence*? How does it understand your instructions or decide how to process information? This is where the **Model (LLM)** comes in.

## What is a Model (LLM)?

Think of the **Model (LLM)** as the Agent's **brain**. LLM stands for **Large Language Model**. These are powerful AI models trained on massive amounts of text data. Because of this training, they gain an incredible ability to:

*   **Understand** human language (like your prompts or instructions).
*   **Generate** human-like text (answers, summaries, code, etc.).
*   **Reason** about information (to some extent).

In our job-finding example from Chapter 1, the **Find Job Agent** needs to understand what "Share job related to python" means and then figure out how to use its [Tool](03_tool_.md) to get relevant results. It also needs to read the job descriptions it finds and *summarize* them for you. All this understanding, reasoning, and generating is powered by the **Model (LLM)** it uses.

Without a Model, an Agent would just be a piece of code following rigid rules. With a Model, it becomes flexible and capable of handling variations in language and generating creative or informative responses.

## How ADK Agents Use Models

In the Google ADK (Application Development Kit), an Agent doesn't *contain* the entire complex LLM inside itself. Instead, it *connects* to a Model that is running somewhere else. This could be a powerful model hosted in the cloud (like Google's Gemini or others) or even a smaller model running right on your own machine using something like the Docker Model Runner this project uses.

The ADK provides a standard way for Agents to talk to different models. A key component for this is often `LiteLlm`.

## LiteLlm: The Universal Translator

`LiteLlm` is used in this project as an interface, like a universal translator. It allows the Agent to interact with various LLMs using a consistent command structure, regardless of *where* the model is running or *what type* of model it is (as long as LiteLLM supports it).

When an Agent is defined, you tell it which Model to use. If you're using `LiteLlm`, you typically configure it with two main pieces of information:

1.  **`model`**: This is the specific name or identifier of the model you want to use. This name is often specific to the endpoint you are connecting to.
2.  **`api_base`**: This is the web address (URL) where the model is accessible. This is where the LiteLlm interface will send requests to the model.

Let's look at the `find_jobs_agent` example again:

```python
from google.adk.agents import LlmAgent
from google.adk.models.lite_llm import LiteLlm
# ... other imports and tool function ...

api_base_url="http://localhost:12434/engines/llama.cpp/v1" # Where the model is running
model_name_at_endpoint="hosted_vllm/ai/llama3.2:1B-Q8_0" # Name of the model at that location

# ... instruction_prompt ...

root_agent = LlmAgent(
    model=LiteLlm( # Using LiteLlm to connect to the model
        model=model_name_at_endpoint, # Specify the model name
        api_base=api_base_url        # Specify where it's running
    ),
    name="job_agent",
    # ... other agent configuration ...
    tools=[job]
)
```

Here, the `job_agent` is told to use a Model configured via `LiteLlm`. It points to a specific `api_base_url` (which, in this project's setup, might be provided by the Docker Model Runner we'll discuss in [Chapter 4: Runner](04_runner_.md)) and tells `LiteLlm` the `model` name to request from that location.

Not all Agents *have* to use `LiteLlm` directly in their definition if they are using a standard ADK model integration (like the default Gemini models via the Google GenAI SDK). Look at the `google_search_agent`:

```python
from google.adk.agents import Agent
from google.adk.tools import google_search

GEMINI_MODEL="gemini-2.0-flash" # Just the name of a standard model

instruction_prompt = """
    You are a research-savvy news assistant...
"""

root_agent = Agent(
    name="news_agent",
    model=GEMINI_MODEL, # Directly specifying a known model name
    description="Google search and provide a summary on topic",
    instruction=instruction_prompt,
    tools=[google_search]
)
```

In this case, the Agent definition is simpler because `GEMINI_MODEL` points to a model that the underlying ADK library knows how to access, likely using a different built-in integration rather than requiring the explicit `LiteLlm` wrapper. However, the *concept* is the same: the Agent is being told which brain (`gemini-2.0-flash`) to use.

## How an Agent Uses the Model (Behind the Scenes)

Let's revisit the flow from Chapter 1, focusing on the Model's role:

```mermaid
sequenceDiagram
    User->>+Runner: Provides Input (e.g., "Find Python jobs")
    Runner->>+Find Job Agent: Passes input message
    Find Job Agent->>Find Job Agent: Reads Instruction ("You're a job-matching assistant...")
    Find Job Agent->>+Model (LLM): Sends Prompt (Input + Instruction) to understand request
    Note over Model (LLM): Model processes input, instructions, and available tools.
    Model (LLM)-->>-Find Job Agent: Responds with a decision (e.g., "Use 'job' tool with 'python' skill")
    Find Job Agent->>+Tool ('job'): Executes job search with "python"
    Tool ('job')-->>-Find Job Agent: Returns job data (JSON)
    Find Job Agent->>+Model (LLM): Sends Prompt (Job Data + Summarization Instruction)
    Note over Model (LLM): Model reads job data and instructions, generates summary.
    Model (LLM)-->>-Find Job Agent: Provides summarized job listings
    Find Job Agent-->>-Runner: Returns final summarized output
    Runner-->>-User: Displays output
```

In this flow:

1.  The **Find Job Agent** receives the user's input and looks at its own `instruction`.
2.  It sends this information, along with details about the [Tools](03_tool_.md) it has access to, to the configured **Model (LLM)** (via `LiteLlm` in this case).
3.  The **Model (LLM)** processes this combined information. It understands the user wants jobs related to "python" and sees that the Agent has a `job` [Tool](03_tool_.md). It decides that using the `job` [Tool](03_tool_.md) is the right action.
4.  The **Model (LLM)** sends back a structured response to the Agent, telling it *which* [Tool](03_tool_.md) to use (`job`) and with *what* input (`python`).
5.  The Agent executes the `job` [Tool](03_tool_.md).
6.  The `job` [Tool](03_tool_.md) returns the search results.
7.  The Agent then sends *these results* and *another instruction* ("Summarize these job listings...") back to the **Model (LLM)**.
8.  The **Model (LLM)** reads the job data and the summarization instruction and generates a human-readable summary.
9.  The **Model (LLM)** sends the summary back to the Agent.
10. The Agent returns the final summary.

This shows that the Model is constantly being consulted by the Agent whenever language understanding, decision making based on language, or text generation is required.

## Choosing the Right Model

The choice of Model can significantly impact your Agent's performance, speed, capabilities, and cost.

*   **Capability:** Different models have different strengths. Some are better at creative writing, others at coding, factual recall, or complex reasoning. The size of the model also matters; larger models are often more capable but require more resources.
*   **Performance (Speed):** Larger models can be slower and require more powerful hardware. Smaller models are often faster and cheaper to run.
*   **Cost:** Cloud-hosted models typically charge per use (based on the amount of text processed). Running models locally or via a dedicated Docker Runner might have upfront hardware costs but potentially lower per-use costs depending on usage volume.
*   **Privacy/Data Handling:** Running models locally or within your own infrastructure using a Docker Model Runner (as highlighted by this project) can offer greater control over your data compared to sending it to third-party cloud APIs.

This project specifically emphasizes using a **Docker Model Runner**. This means you can run various LLMs locally or within your controlled environment, providing flexibility and potentially leveraging hardware you already have. `LiteLlm` is the bridge that lets the ADK Agents easily talk to these locally hosted models via their `api_base` URL.

## In Summary

The **Model (LLM)** is the intelligence engine powering your Agent. It's a Large Language Model that the Agent consults via an interface like `LiteLlm` to understand instructions, process information, make decisions (like which [Tool](03_tool_.md) to use), and generate responses. The project uses `LiteLlm` to connect Agents to Models, including those running locally via a Docker Model Runner. Choosing the right Model is crucial for your Agent's effectiveness and performance.

Now that we understand the Agent (the worker) and the Model (the brain), let's look at what allows the Agent to interact with the outside world: the [Tool](03_tool_.md).

[Next Chapter: Tool](03_tool_.md)

---