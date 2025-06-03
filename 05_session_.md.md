# Chapter 5: Session

Welcome back! So far in this tutorial, we've learned about the individual parts of our AI system: the **[Agent](01_agent_.md)** (the worker), the **[Model (LLM)](02_model__llm__.md)** (the brain), the **[Tool](03_tool_.md)** (the hands), and the **[Runner](04_runner_.md)** (the conductor that brings them together for a single interaction).

But what happens if you have a conversation that lasts more than one turn? What if your workflow requires several different [Agents](01_agent_.md) to work together, one after the other, passing information between them?

Imagine our code review example from [Chapter 4: Runner](04_runner_.md). The `CodeWriterAgent` writes code, the `CodeReviewerAgent` reviews that *specific* code, and the `CodeRefactorerAgent` updates the *original code* based on the *reviewer's comments*. For this to work, the agents need to share information and remember what happened previously in the interaction.

This is where the **Session** comes in.

## What is a Session?

Think back to our analogy of a team of experts working on a problem. If they are working on the same problem over time, they need a way to keep track of:

1.  **The conversation so far:** What has the user asked? What have the experts said?
2.  **Important notes or findings:** What pieces of information has someone discovered that others might need later? What is the current status of the task?

A **Session** in this project is exactly this shared context for an ongoing interaction or conversation with a specific user. It's like their shared **whiteboard** or the team's **short-term memory**.

It holds two main things:

*   **Message History:** A log of all the messages exchanged so far in this particular conversation thread. This is crucial for [Models (LLMs)](02_model__llm__.md) to understand the context of the current turn.
*   **State:** A key-value store (like a Python dictionary) where [Agents](01_agent_.md) can store and retrieve information that needs to be shared or remembered across multiple steps or turns.

Let's look at the **State** more closely. This key-value store is vital. When one [Agent](01_agent_.md) finds a piece of information, it can write it to the Session's state under a specific key. Later, another [Agent](01_agent_.md) in the same workflow or in a subsequent turn can read that information from the state using the same key.

| Component        | Role regarding Session State                                  |
| :--------------- | :------------------------------------------------------------ |
| **Session**      | Holds the State (key-value store) and Message History.        |
| **[Agent](01_agent_.md)** | Reads information *from* the State. Writes information *to* the State (often using `output_key`). |
| **[Runner](04_runner_.md)** | Loads the correct Session at the start of a turn. Passes the Session object to the Root [Agent](01_agent_.md). Saves the updated Session at the end of a turn. |

The **[Runner](04_runner_.md)** makes sure the right **Session** is available to the **[Agent(s)](01_agent_.md)** working on a specific conversation, and the **[Agents](01_agent_.md)** use the Session to remember things and share notes on the whiteboard (the state).

## Why is Session Needed?

Without a Session, each call to the [Runner](04_runner_.md) would be like starting a brand new conversation.

*   The [Model (LLM)](02_model__llm__.md) wouldn't remember past messages, making follow-up questions or refining previous answers impossible.
*   [Agents](01_agent_.md) in a sequence or parallel workflow couldn't pass data. The Code Reviewer wouldn't know what code the Writer produced, and the Refactorer wouldn't know the review comments.

The Session provides the essential continuity and shared context required for any non-trivial AI application involving multi-step processes or conversations.

## How the Runner Manages Sessions

As we saw in [Chapter 4: Runner](04_runner_.md), the **[Runner](04_runner_.md)** is configured with a `session_service`. This service is responsible for finding or creating the correct Session object based on the `user_id` and `session_id` provided when you call `runner.run()`.

For this tutorial, we use the simplest service: `InMemorySessionService`. This service stores sessions in your computer's memory. It's great for examples but means the session state is lost when the application stops.

Let's see how it's used (simplified from `agents/sequential_agent/agent.py`):

```python
# Inside agents/sequential_agent/agent.py

from google.adk.sessions import InMemorySessionService
from google.adk.runners import Runner
# ... import agent definitions (root_agent) ...

APP_NAME = "code_app"
USER_ID = "user_01"
SESSION_ID = "session_01"

# 1. Create a session service
session_service = InMemorySessionService()

# 2. (Optional but good to see) Explicitly create a session for a user/ID
# The Runner will create one implicitly if it doesn't exist, but this shows the ID
# session = session_service.create_session(
#     app_name=APP_NAME, user_id=USER_ID, session_id=SESSION_ID
# )

# 3. Create the Runner, passing the session service
runner = Runner(agent=root_agent, app_name=APP_NAME, session_service=session_service)

# ... call_agent function uses runner.run(user_id, session_id, ...) ...
```

In this code:

1.  We import `InMemorySessionService` and `Runner`.
2.  We create an instance of `InMemorySessionService`.
3.  When we create the `Runner`, we pass our `session_service` instance to it.
4.  Later, when we call `runner.run(user_id=USER_ID, session_id=SESSION_ID, ...)`, the `Runner` uses the `session_service` to load or create the session linked to `user_01` and `session_01`.

Every time you call `runner.run()` with the *same* `user_id` and `session_id`, the **[Runner](04_runner_.md)** will load the *same* **Session** object, including its message history and state. After the [Agent](01_agent_.md) workflow finishes, the **[Runner](04_runner_.md)** saves the updated **Session** state using the `session_service`.

## How Agents Interact with Session State

Agents primarily interact with the Session's **State** (the key-value store) to share information. There are two common ways this happens in ADK:

1.  **Writing to State:** An [Agent](01_agent_.md) can be configured with an `output_key`. When the [Agent](01_agent_.md) finishes its task and produces output, the **[Runner](04_runner_.md)** automatically saves that output into the current **Session's** state using the specified `output_key`.
2.  **Reading from State:** An [Agent's](01_agent_.md) instructions ([Model (LLM)](02_model__llm__.md) prompt) can reference keys in the Session state. The [Runner](04_runner_.md) and underlying ADK framework ensure that the current state is available to the [Model (LLM)](02_model__llm__.md) so it can use that information when processing the agent's instruction.

Let's see this in the `sequential_agent.py` example:

```python
# Inside agents/sequential_agent/agent.py

# ... imports ...

# Define keys for state
STATE_GENERATED_CODE = "generated_code"
STATE_REVIEW_COMMENTS = "review_comments"
STATE_REFACTORED_CODE = "refactored_code"

# Code Writer Agent - writes its output to STATE_GENERATED_CODE
code_writer_agent = LlmAgent(
    # ... model, name, description ...
    instruction="""You are a Code Writer AI.
    Based on the user's request, write the initial HTML code.
    Output *only* the raw code block.
    """,
    output_key=STATE_GENERATED_CODE # <-- Writes its output here
)

# Code Reviewer Agent - reads from STATE_GENERATED_CODE and writes to STATE_REVIEW_COMMENTS
code_reviewer_agent = LlmAgent(
    # ... model, name, description ...
    instruction=f"""You are a Code Reviewer AI.
    Review the HTML code provided in the session state under the key '{STATE_GENERATED_CODE}'. # <-- Reads from here (via instruction)
    Provide constructive feedback...
    Output only the review comments.
    """,
    output_key=STATE_REVIEW_COMMENTS # <-- Writes its output here
)

# Code Refactorer Agent - reads from STATE_GENERATED_CODE and STATE_REVIEW_COMMENTS
code_refactor_agent = LlmAgent(
    # ... model, name, description ...
    instruction=f"""You are a Code Refactorer AI.
    Take the original HTML code provided in the session state key '{STATE_GENERATED_CODE}' # <-- Reads from here (via instruction)
    and the review comments found in the session state key '{STATE_REVIEW_COMMENTS}'. # <-- Reads from here (via instruction)
    Refactor the original code...
    Output *only* the final, refactored code block.
    """,
    output_key=STATE_REFACTORED_CODE # <-- Writes its output here
)

# ... SequentialAgent composed of these sub_agents ...
# ... Session Service and Runner setup ...
```

In this simplified view:

*   The `code_writer_agent` runs first. Its output (the generated code) is automatically saved by the [Runner](04_runner_.md) into the Session's state under the key `"generated_code"`.
*   The `code_reviewer_agent` runs next. Its `instruction` tells the [Model (LLM)](02_model__llm__.md) to look for the code in the state key `"generated_code"`. The [Model (LLM)](02_model__llm__.md) receives this state data, performs the review based on the instruction, and its output (the review comments) is saved by the [Runner](04_runner_.md) into the state under `"review_comments"`.
*   Finally, the `code_refactor_agent` runs. Its `instruction` tells the [Model (LLM)](02_model__llm__.md) to look for *both* the original code (`"generated_code"`) and the comments (`"review_comments"`) in the state. The [Model (LLM)](02_model__llm__.md) uses both pieces of information to generate the refactored code, which is saved under `"refactored_code"`.

The Session's state acts as the central hub where information flows between these sequential steps without needing complex explicit passing of variables in your main code logic.

## How it Works (Behind the Scenes)

Let's visualize how the **Session** is used by the **[Runner](04_runner_.md)** and **[Agents](01_agent_.md)** in our code review example flow:

```mermaid
sequenceDiagram
    User->>+Runner: Provides Input ("Write simple HTML")
    Runner->>+Session Service: Load/Create Session (user_01, session_01)
    Session Service-->>-Runner: Returns Session object
    Runner->>+Code Writer Agent: execute(message, Session)
    Note over Code Writer Agent: Agent uses LLM/Tools. Generates code.
    Code Writer Agent->>Session: Write output to state["generated_code"]
    Code Writer Agent-->>-Runner: Returns events, including output
    Runner->>+Code Reviewer Agent: execute(message, Session)
    Note over Code Reviewer Agent: Agent reads state["generated_code"]. Uses LLM/Tools. Generates review.
    Code Reviewer Agent->>Session: Write output to state["review_comments"]
    Code Reviewer Agent-->>-Runner: Returns events, including output
    Runner->>+Code Refactorer Agent: execute(message, Session)
    Note over Code Refactorer Agent: Agent reads state["generated_code"] & state["review_comments"]. Uses LLM/Tools. Generates refactored code.
    Code Refactorer Agent->>Session: Write output to state["refactored_code"]
    Code Refactorer Agent-->>-Runner: Returns events, including final output
    Runner->>+Session Service: Save Session (user_01, session_01)
    Session Service-->>-Runner: Confirmation
    Runner-->>-User: Delivers Final Output (from state["refactored_code"] or events)
```

1.  The **User** gives input to the **[Runner](04_runner_.md)**.
2.  The **[Runner](04_runner_.md)** asks the **Session Service** to load the Session for this specific user and session ID. If none exists, the service creates one.
3.  The **Session Service** returns the **Session** object to the **[Runner](04_runner_.md)**.
4.  The **[Runner](04_runner_.md)** starts the workflow by calling the Root [Agent](01_agent_.md) (`SequentialAgent` in this case), passing the user's input and the **Session** object.
5.  The `SequentialAgent` calls the `CodeWriterAgent`. The `CodeWriterAgent` performs its task (using its [Model (LLM)](02_model__llm__.md) and potentially [Tools](03_tool_.md)). Its output is written to the **Session's** state under the key `"generated_code"`.
6.  The `CodeWriterAgent` finishes and returns control (and events) to the `SequentialAgent`, which then calls the `CodeReviewerAgent`, again passing the *same* **Session** object.
7.  The `CodeReviewerAgent` reads the code from the **Session's** state (guided by its instruction) and performs its task. Its output (the comments) is written to the **Session's** state under `"review_comments"`.
8.  This continues with the `CodeRefactorerAgent`, which reads both pieces of information from the **Session's** state and writes the final code to `"refactored_code"`.
9.  Once the Root [Agent](01_agent_.md) workflow is complete, the **[Runner](04_runner_.md)** automatically takes the final state of the **Session** object and uses the **Session Service** to save it (e.g., back into memory for `InMemorySessionService`).
10. The **[Runner](04_runner_.md)** then returns the events (including the final output) to your application code, which displays it to the **User**.

This shows how the **Session** object is continuously updated and shared across the different **[Agents](01_agent_.md)** as they execute within a single `runner.run()` call, maintaining context and passing data seamlessly.

## Beyond In-Memory

While `InMemorySessionService` is useful for learning and simple examples, real-world applications need sessions to persist even if the server restarts. For that, you would use a `session_service` implementation that saves sessions to a database (like PostgreSQL, Redis, etc.). The ADK likely provides or allows you to implement such services. The key is that the core concepts of **Session** and **State** remain the same – just the storage mechanism changes.

## In Summary

The **Session** is fundamental for building conversational or multi-step AI applications with Agents. It provides the necessary memory and context by storing the message history and, critically, a **State** key-value store. **[Agents](01_agent_.md)** use this state to share information and remember progress across steps, often by writing their output to specific state keys (`output_key`) and reading from state keys referenced in their instructions. The **[Runner](04_runner_.md)** is responsible for loading and saving the correct **Session** for each interaction.

Understanding the **Session** is key to building more complex workflows, which we'll explore next when we look at how multiple agents can be composed together to tackle bigger problems.

[Next Chapter: Agent Composition (Sequential, Parallel, Loop)](06_agent_composition__sequential__parallel__loop__.md)

---