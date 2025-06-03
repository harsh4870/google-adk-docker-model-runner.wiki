# Chapter 4: Runner

Welcome back! In our journey through the Google ADK Docker Model Runner, we've explored the fundamental building blocks: the **[Agent](01_agent_.md)** (the specialized worker), the **[Model (LLM)](02_model__llm__.md)** (the brain providing intelligence), and the **[Tool](03_tool_.md)** (the hands enabling external actions).

Now, let's talk about the crucial piece that brings all of these together and actually makes the system *do* something when a user interacts with it. This is the **Runner**.

## What is a Runner?

Imagine you have a team of specialized experts ([Agents](01_agent_.md)), each with access to powerful brains ([Models (LLMs)](02_model__llm__.md)) and useful gadgets ([Tools](03_tool_.md)). How do you tell them what to do? How do you make sure the right expert works on the right part of the problem, and that their work flows smoothly from one to the next?

This is the job of the **Runner**.

The **Runner** is the **execution engine** or the **conductor** of your Agent system. It's the component you interact with to start a process. You give the Runner a starting [Agent](01_agent_.md) (often called the "root agent") and a user query, and the Runner takes over, orchestrating the steps the [Agent](01_agent_.md) needs to perform.

Its main responsibilities are:

1.  **Receiving the User Query:** It's the initial entry point for user interaction.
2.  **Starting the Agent Execution:** It kicks off the process by telling the designated starting [Agent](01_agent_.md) to begin.
3.  **Managing the Flow:** For simple single agents, it's straightforward. But for more complex systems involving multiple [Agents](01_agent_.md) working together ([Agent Composition](06_agent_composition__sequential__parallel__loop__.md) - coming in Chapter 6!), the Runner manages the execution order (like in a [Sequential Agent](06_agent_composition__sequential__parallel__loop__.md)), handles tasks running at the same time (like in a [Parallel Agent](06_agent_composition__sequential__parallel__loop__.md)), and ensures information is passed correctly between them.
4.  **Leveraging the [Session](05_session__.md):** The Runner works closely with a [Session](05_session__.md) ([Chapter 5: Session](05_session__.md)) to keep track of the conversation history, shared data, and the overall state of the workflow as the [Agents](01_agent_.md) execute.

Think of the Runner as the main loop of your Agent application. It receives input, triggers the necessary steps using the configured [Agents](01_agent_.md), and delivers the final output back to the user.

## How to Use a Runner

Using a Runner is quite simple. You need three main things to create one:

1.  The "root" or starting **[Agent](01_agent_.md)** that begins the workflow.
2.  An `app_name` to identify your application.
3.  A **[Session](05_session__.md)** service to manage session state ([Chapter 5: Session](05_session__.md)).

Let's look at how the Runner is set up and called in one of the examples, like the `sequential_agent` (`agents/sequential_agent/agent.py`).

First, after defining the individual agents (`code_writer_agent`, `code_reviewer_agent`, `code_refactor_agent`), a "root" agent is created that composes them (a `SequentialAgent` - more on composition in Chapter 6):

```python
# Inside agents/sequential_agent/agent.py

# ... definitions of code_writer_agent, code_reviewer_agent, code_refactor_agent ...

root_agent = SequentialAgent(
    name="CodePipelineAgent",
    sub_agents=[code_writer_agent, code_reviewer_agent, code_refactor_agent]
)

# ... rest of the setup ...
```

This `root_agent` is the entry point for this workflow. The Runner will start by executing this `SequentialAgent`.

Next, you need a way to manage sessions. This example uses a simple `InMemorySessionService`:

```python
# Inside agents/sequential_agent/agent.py

# ... definition of root_agent ...

from google.adk.sessions import InMemorySessionService

session_service = InMemorySessionService()

# We often create or get a specific session using user_id and session_id
# Although the Runner can do this implicitly if needed, it's good practice
# to understand session management. More on this in Chapter 5!
session = session_service.create_session(app_name="code_app", user_id="user_01", session_id="session_01")

# ... rest of the setup ...
```

The `session_service` is what the Runner will use internally to store and retrieve the state for a specific conversation (`user_id` + `session_id`).

Now, you can create the `Runner` instance:

```python
# Inside agents/sequential_agent/agent.py

# ... definition of root_agent and session_service ...

from google.adk.runners import Runner

runner = Runner(agent=root_agent, app_name="code_app", session_service=session_service)

# ... rest of the code including the call_agent function ...
```

You instantiate the `Runner` by passing it the `root_agent`, your `app_name`, and the `session_service`. This sets up the engine, telling it *what* workflow to run (starting with `root_agent`) and *how* to manage state (using `session_service`).

Finally, to actually trigger the workflow with a user query, you call the `run()` method on the `runner` instance:

```python
# Inside agents/sequential_agent/agent.py

# ... definition of runner ...

from google.genai import types

def call_agent(query):
    # Create the message content for the user query
    content = types.Content(role='user', parts=[types.Part(text=query)])

    # Run the workflow for a specific user and session
    events = runner.run(user_id="user_01", session_id="session_01", new_message=content)

    # Process the results (events)
    for event in events:
        if event.is_final_response():
            final_response = event.content.parts[0].text
            print("Agent Response: ", final_response)

# Example call to start the workflow
call_agent("Review code")
```

The `runner.run()` method is the core call. You provide the `user_id` and `session_id` to identify the specific conversation context (so the Runner knows which [Session](05_session__.md) state to load/save), and the `new_message` which is the user's input.

The `run()` method returns a list of `events`. These events represent what happened during the execution – messages generated by agents, tools being called, errors, and importantly, the final response. You then iterate through these events to find the relevant information, like the final output to show the user.

## How it Works (Behind the Scenes)

Let's visualize the Runner's role in a simplified flow:

```mermaid
sequenceDiagram
    User->>+Runner: Provides Input (e.g., "Plan a trip")
    Runner->>Runner: Loads/Creates Session for user/session ID
    Runner->>+Root Agent: Passes Input + Session
    Note over Root Agent: Agent(s) execute steps, use Models/Tools, update Session state.
    Root Agent-->>-Runner: Returns execution events (including final output)
    Runner->>Runner: Saves updated Session state
    Runner-->>-User: Delivers Final Output (from events)
```

Here's what's happening step-by-step when you call `runner.run()`:

1.  The **User** provides input, which you pass to the **Runner** via the `run()` method.
2.  The **Runner** receives the `user_id`, `session_id`, and `new_message`. It asks the configured `session_service` to load the existing **[Session](05_session__.md)** state associated with that `user_id` and `session_id`, or create a new one if it doesn't exist.
3.  The **Runner** then initiates the execution by calling the `execute()` method of the **Root [Agent](01_agent_.md)** (the one you passed when creating the Runner). It passes the user's `new_message` and the loaded **[Session](05_session__.md)** object to the Root [Agent](01_agent_.md).
4.  The **Root [Agent](01_agent_.md)** (which might be a simple [LlmAgent](01_agent_.md) or a composed agent like [Sequential](06_agent_composition__sequential__parallel__loop__.md), [Parallel](06_agent_composition__sequential__parallel__loop__.md), or [Loop](06_agent_composition__sequential__parallel__loop__.md)) starts its work. As it executes, it interacts with its **[Model (LLM)](02_model__llm__.md)**, uses **[Tools](03_tool_.md)**, generates intermediate thoughts or messages, and importantly, reads from and writes to the **[Session](05_session__.md)** object to maintain state across its own steps and potentially pass information to other sub-agents.
5.  Once the Root [Agent](01_agent_.md) (and any sub-agents it calls) finishes its execution for this turn, it returns a list of `events` back to the **Runner**.
6.  The **Runner** receives the `events`. It also automatically handles saving the potentially updated **[Session](05_session__.md)** state back using the `session_service`, so it's ready for the next turn of conversation.
7.  The **Runner** then returns the list of `events` to your application code (where you called `run()`).
8.  Your application code can then process these `events` to extract the final response or any other relevant information to display to the **User**.

This flow highlights that the Runner acts as the controller, managing the lifecycle of a single interaction, providing the context ([Session](05_session__.md)) to the [Agent](01_agent_.md), and handling the results.

## Runner and Composed Agents

While the Runner works for simple, single [Agents](01_agent_.md), its power becomes even more evident when dealing with [composed agents](06_agent_composition__sequential__parallel__loop__.md) ([Sequential](06_agent_composition__sequential__parallel__loop__.md), [Parallel](06_agent_composition__sequential__parallel__loop__.md), [Loop](06_agent_composition__sequential__parallel__loop__.md)). In these cases, the Root [Agent](01_agent_.md) isn't doing all the work itself. It delegates tasks to its `sub_agents`. The Runner provides the execution context that allows these sub-agents to run, often sequentially or in parallel as defined by the parent composed agent. The Runner ensures they all operate within the same **[Session](05_session__.md)**, allowing data to flow between them via the session state.

## In Summary

The **Runner** is the operational core of your Agent application. It's the execution engine that receives user input, initiates the workflow by calling the root [Agent](01_agent_.md), manages the execution flow (especially for composed agents), and relies on the **[Session](05_session__.md)** to maintain state throughout the process. You instantiate it with your root [Agent](01_agent_.md) and a [Session](05_session__.md) service and trigger it with the `run()` method.

We've mentioned the **[Session](05_session__.md)** multiple times as crucial for the Runner and Agents to maintain state. Let's dive into that concept next to understand how conversations and data persistence work in this system.

[Next Chapter: Session](05_session__.md)

---
