# Chapter 6: Agent Composition (Sequential, Parallel, Loop)

Welcome back! In our previous chapters, we learned about the core pieces of an AI system using the Google ADK: the **[Agent](01_agent_.md)** (our specialized worker), the **[Model (LLM)](02_model__llm__.md)** (its intelligent brain), the **[Tool](03_tool_.md)** (its external capabilities), the **[Runner](04_runner_.md)** (the engine that kicks off a workflow), and the **[Session](05_session__.md)** (the shared memory and context).

So far, we've mostly looked at how a *single* [Agent](01_agent_.md) works when triggered by the [Runner](04_runner_.md). But what about solving more complex problems that require multiple steps or involve different kinds of expertise?

Imagine you want to automate a complex process, like:

1.  Finding market trends.
2.  Analyzing competitor activity.
3.  Gathering customer sentiment.
4.  Combining all this information into a final report.

Could a single [Agent](01_agent_.md) do all of this perfectly? Maybe, but it would need a very complex instruction and access to many [Tools](03_tool_.md). A better approach is often to break down the problem into smaller tasks and assign each task to a specialized [Agent](01_agent_.md).

This is where **Agent Composition** comes in.

## What is Agent Composition?

**Agent Composition** is the concept of building sophisticated workflows by combining simpler [Agents](01_agent_.md) together. Instead of one massive, complex agent, you create several smaller, specialized agents and define *how* they should work together.

Think of it like building a factory assembly line or coordinating a team project. Different workers (Agents) handle different steps or tasks, and their efforts are coordinated to achieve a larger goal.

ADK provides built-in ways to compose agents. The most common methods defining how sub-agents interact are:

*   **Sequential Composition:** Agents run strictly one after another.
*   **Parallel Composition:** Agents run simultaneously.
*   **Loop Composition:** A group of agents repeats execution.

These composition patterns define the overall architecture of your agent application, dictating the flow of information and execution.

Let's look at each type using examples from the project code.

## Sequential Composition: The Assembly Line

**Sequential composition** is the simplest form. Agents are arranged in a specific order, and the [Runner](04_runner_.md) executes them one by one. The output or state changes from an earlier agent can be used as input or context for the later agents.

**Use Case:** Our code review example from previous chapters is a perfect fit for a sequential workflow:

1.  **Write Code:** A `CodeWriterAgent` generates the initial code.
2.  **Review Code:** A `CodeReviewerAgent` takes the generated code and provides feedback.
3.  **Refactor Code:** A `CodeRefactorerAgent` takes the original code and the review feedback to produce the final, improved code.

These steps *must* happen in this specific order. The reviewer needs the code from the writer, and the refactorer needs both the original code and the review comments.

**How it's Defined:** You use the `SequentialAgent` class and provide a list of `sub_agents` in the desired order.

Look at `agents/sequential_agent/agent.py`:

```python
# Inside agents/sequential_agent/agent.py

from google.adk.agents.sequential_agent import SequentialAgent
# ... other imports and definitions of individual agents ...

# Define keys for state (used for sharing data)
STATE_GENERATED_CODE = "generated_code"
STATE_REVIEW_COMMENTS = "review_comments"
STATE_REFACTORED_CODE = "refactored_code"

# Define the individual sub-agents (simplified for brevity)
code_writer_agent = LlmAgent(
    name="CodeWriterAgent", # ... config ...
    instruction="...", # Writes code
    output_key=STATE_GENERATED_CODE # Output goes to session state
)

code_reviewer_agent = LlmAgent(
    name="CodeReviewerAgent", # ... config ...
    instruction=f"""...
    Review the HTML code provided in the session state under the key '{STATE_GENERATED_CODE}'.
    ...""", # Reads code from state
    output_key=STATE_REVIEW_COMMENTS # Output goes to session state
)

code_refactor_agent = LlmAgent(
    name="CodeRefactorerAgent", # ... config ...
    instruction=f"""...
    Take the original HTML code... key '{STATE_GENERATED_CODE}'
    and the review comments... key '{STATE_REVIEW_COMMENTS}'.
    Refactor...""", # Reads original code AND comments from state
    output_key=STATE_REFACTORED_CODE # Final output goes to state
)

# Compose them sequentially!
root_agent = SequentialAgent(
    name="CodePipelineAgent",
    sub_agents=[code_writer_agent, code_reviewer_agent, code_refactor_agent]
)

# ... Runner and Session setup using this root_agent ...
```

Here, `root_agent` is a `SequentialAgent`. Its `sub_agents` list defines the order: first `code_writer_agent`, then `code_reviewer_agent`, and finally `code_refactor_agent`. This `SequentialAgent` is then passed to the [Runner](04_runner_.md) as the starting point.

**How it Works (Behind the Scenes):** When the [Runner](04_runner_.md) executes the `SequentialAgent`, it simply iterates through the `sub_agents` list. For each sub-agent, it calls that sub-agent's `execute` method, passing the current [Session](05_session__.md) object.

Crucially, as explained in [Chapter 5: Session](05_session__.md), the `output_key` of each sub-agent ensures its result is automatically saved into the **[Session](05_session__.md)'s** state. Subsequent agents read this state based on their instructions.

```mermaid
sequenceDiagram
    User->>+Runner: run(query, session_id)
    Runner->>Runner: Load Session
    Runner->>+Sequential Agent: execute(query, Session)
    Sequential Agent->>+Code Writer Agent: execute(query, Session)
    Code Writer Agent->>Session: Write output to state["generated_code"]
    Code Writer Agent-->>-Sequential Agent: Return results
    Sequential Agent->>+Code Reviewer Agent: execute(query, Session)
    Note over Code Reviewer Agent: Reads state["generated_code"]
    Code Reviewer Agent->>Session: Write output to state["review_comments"]
    Code Reviewer Agent-->>-Sequential Agent: Return results
    Sequential Agent->>+Code Refactorer Agent: execute(query, Session)
    Note over Code Refactorer Agent: Reads state["generated_code"], state["review_comments"]
    Code Refactorer Agent->>Session: Write output to state["refactored_code"]
    Code Refactorer Agent-->>-Sequential Agent: Return results
    Sequential Agent-->>-Runner: Return combined results
    Runner->>Runner: Save Session
    Runner-->>-User: Deliver final output
```

In this diagram:

1.  The **[Runner](04_runner_.md)** loads the [Session](05_session__.md) and calls the `SequentialAgent`.
2.  The `SequentialAgent` calls the first sub-agent, `CodeWriterAgent`.
3.  `CodeWriterAgent` runs and writes its output to the [Session's](05_session__.md) state via its `output_key`.
4.  `CodeWriterAgent` finishes, and the `SequentialAgent` then calls the next sub-agent, `CodeReviewerAgent`, passing the *same* [Session](05_session__.md) (which now contains the generated code).
5.  `CodeReviewerAgent` runs (its [Model (LLM)](02_model__llm__.md) uses the state info via its instruction) and writes its output to the state.
6.  This repeats for `CodeRefactorerAgent`, which reads from the state and writes the final result.
7.  Finally, the `SequentialAgent` finishes, and the **[Runner](04_runner_.md)** saves the updated [Session](05_session__.md).

Sequential composition is ideal when tasks have dependencies and must be performed in a specific order, with information flowing from one step to the next, typically managed via the **[Session](05_session__.md)** state.

## Parallel Composition: Working Side-by-Side

**Parallel composition** allows multiple agents to execute their tasks *at the same time*. This is incredibly useful when you have several tasks that are independent of each other and don't rely on the output of the others to start. Running them in parallel can significantly speed up the overall workflow.

**Use Case:** Our market analysis example fits well here:

1.  Find Market Trends.
2.  Analyze Competitor Activity.
3.  Gather Customer Sentiment.

These three research tasks can happen simultaneously. The Trend Detector doesn't need the Competitor Analyst's results to start its work, and vice-versa. Once all are complete, you might have a final agent that gathers and summarizes their findings.

**How it's Defined:** You use the `ParallelAgent` class and provide a list of `sub_agents`.

Look at `agents/parallel_agent/agent.py`:

```python
# Inside agents/parallel_agent/agent.py

from google.adk.agents.parallel_agent import ParallelAgent
# ... other imports and definitions of individual agents ...

# Define the individual sub-agents (simplified for brevity)
competitor_agent = LlmAgent(
    name="CompetitorAnalyst", # ... config ...
    instruction="...", # Analyzes competitors
    output_key="competitor_analysis" # Output goes to state
)

trend_agent = LlmAgent(
    name="TrendDetector", # ... config ...
    instruction="...", # Identifies trends
    output_key="trend_insights" # Output goes to state
)

sentiment_agent = LlmAgent(
    name="SentimentAnalyzer", # ... config ...
    instruction="...", # Analyzes sentiment
    output_key="sentiment_summary" # Output goes to state
)

# Compose them in parallel!
root_agent = ParallelAgent(
    name="MarketIntelAgent",
    sub_agents=[competitor_agent, trend_agent, sentiment_agent]
)

# ... Runner and Session setup using this root_agent ...
```

The structure is similar to `SequentialAgent`, but using `ParallelAgent` tells the [Runner](04_runner_.md) to execute these `sub_agents` concurrently rather than one by one.

**How it Works (Behind the Scenes):** When the [Runner](04_runner_.md) executes the `ParallelAgent`, it initiates the execution of all `sub_agents` at roughly the same time. It waits for *all* of them to complete before the `ParallelAgent` itself finishes.

Each sub-agent still receives the current [Session](05_session__.md) object and can read from or write to the state independently. This is often how results are shared or gathered after the parallel execution is done – a subsequent agent (often in a sequential step after the parallel one) can read the results written to the state by the parallel agents.

```mermaid
sequenceDiagram
    User->>+Runner: run(query, session_id)
    Runner->>Runner: Load Session
    Runner->>+Parallel Agent: execute(query, Session)
    Parallel Agent->>+Competitor Agent: execute(query, Session)
    Parallel Agent->>+Trend Agent: execute(query, Session)
    Parallel Agent->>+Sentiment Agent: execute(query, Session)

    Competitor Agent->>Session: Write output to state["competitor_analysis"]
    Trend Agent->>Session: Write output to state["trend_insights"]
    Sentiment Agent->>Session: Write output to state["sentiment_summary"]

    Competitor Agent-->>-Parallel Agent: Return results
    Trend Agent-->>-Parallel Agent: Return results
    Sentiment Agent-->>-Parallel Agent: Return results

    Note over Parallel Agent: Waits for all sub-agents to finish
    Parallel Agent-->>-Runner: Return combined results
    Runner->>Runner: Save Session
    Runner-->>-User: Deliver final output (or pass to next sequential agent)
```

In this diagram:

1.  The **[Runner](04_runner_.md)** loads the [Session](05_session__.md) and calls the `ParallelAgent`.
2.  The `ParallelAgent` calls *all* its sub-agents (`Competitor Agent`, `Trend Agent`, `Sentiment Agent`) nearly simultaneously.
3.  Each sub-agent runs independently and writes its result to the [Session's](05_session__.md) state using its `output_key`.
4.  The `ParallelAgent` waits for all three sub-agents to finish.
5.  Once they are all done, the `ParallelAgent` finishes, returning results (potentially aggregating outputs or just returning the updated session state) to the **[Runner](04_runner_.md)**.
6.  The **[Runner](04_runner_.md)** saves the updated [Session](05_session__.md) state (which now contains the analysis, trends, and sentiment) and can then output the result or pass it to a next step if the `ParallelAgent` was part of a larger sequence.

Parallel composition is excellent for executing multiple independent tasks concurrently, improving efficiency when waiting on one task doesn't prevent others from starting.

## Loop Composition: Iterative Refinement

**Loop composition** allows a set of agents to repeat execution multiple times. This is powerful for iterative processes where you want an agent or a group of agents to refine a result, try something multiple ways, or process items in a list.

**Use Case:** The recipe example in the project demonstrates a simple loop for refinement:

1.  A `RecipeAgent` generates a recipe.
2.  A `DieticianAgent` reviews the recipe and provides feedback.
3.  The `RecipeAgent` runs *again*, taking the feedback into account to generate an improved recipe.
4.  Optionally, the Dietician could review *again*, and the Recipe Agent could refine further.

This process repeats a set number of times or until a condition is met (though the example uses a fixed number of iterations).

**How it's Defined:** You use the `LoopAgent` class, providing the `sub_agents` to run within the loop and parameters like `max_iterations` or a condition.

Look at `agents/loop_agent/agent.py`:

```python
# Inside agents/loop_agent/agent.py

from google.adk.agents.loop_agent import LoopAgent
# ... other imports and definitions of individual agents ...

# Define keys for state
STATE_RECIPE = "generated_recipe"
STATE_DIET_FEEDBACK = "diet_feedback"
# ... other state keys ...

# Define the individual sub-agents (simplified for brevity)
recipe_generator = LlmAgent(
    name="RecipeAgent", # ... config ...
    instruction=f"""...
    If feedback exists in '{STATE_DIET_FEEDBACK}', modify the recipe accordingly.
    Output only the recipe.
    """, # Reads feedback from state
    description="Generates or improves a recipe.",
    output_key=STATE_RECIPE # Output goes to state
)

dietician_agent = LlmAgent(
    name="DieticianAgent", # ... config ...
    instruction=f"""...
    Review the recipe in '{STATE_RECIPE}'.
    Suggest 1-2 brief improvements...
    Output only the feedback.
    """, # Reads recipe from state
    description="Gives nutritional feedback...",
    output_key=STATE_DIET_FEEDBACK # Output goes to state
)

# Compose them in a loop!
root_agent = LoopAgent(
    name="RecipeDietLoop",
    sub_agents=[recipe_generator, dietician_agent], # Agents to run in each iteration
    max_iterations=2 # Loop runs twice
)

# ... Runner and Session setup using this root_agent ...
```

Here, `root_agent` is a `LoopAgent`. It will execute the list of `sub_agents` (`recipe_generator`, `dietician_agent`) repeatedly, up to `max_iterations` times.

**How it Works (Behind the Scenes):** When the [Runner](04_runner_.md) executes the `LoopAgent`, the `LoopAgent` enters a loop. In each iteration, it executes its `sub_agents` (in sequence, if there's more than one, like in this example). The loop continues until the `max_iterations` are reached or a specified stop condition becomes true.

Again, the **[Session](05_session__.md)** is critical. Information generated in one iteration (like the initial recipe or the feedback) is stored in the [Session's](05_session__.md) state. Agents in subsequent iterations (like the `recipe_generator` receiving feedback) can then read this updated state.

```mermaid
sequenceDiagram
    User->>+Runner: run(query, session_id)
    Runner->>Runner: Load Session
    Runner->>+Loop Agent: execute(query, Session)
    Loop Agent->>Loop Agent: Start Iteration 1
    Loop Agent->>+Recipe Agent: execute(query, Session)
    Recipe Agent->>Session: Write recipe to state["generated_recipe"]
    Recipe Agent-->>-Loop Agent: Return results
    Loop Agent->>+Dietician Agent: execute(query, Session)
    Note over Dietician Agent: Reads state["generated_recipe"]
    Dietician Agent->>Session: Write feedback to state["diet_feedback"]
    Dietician Agent-->>-Loop Agent: Return results
    Loop Agent->>Loop Agent: Check Iteration Count (Iteration 1 done)
    Loop Agent->>Loop Agent: Start Iteration 2
    Loop Agent->>+Recipe Agent: execute(query, Session)
    Note over Recipe Agent: Reads state["diet_feedback"]
    Recipe Agent->>Session: Write *updated* recipe to state["generated_recipe"]
    Recipe Agent-->>-Loop Agent: Return results
    Loop Agent->>+Dietician Agent: execute(query, Session)
    Note over Dietician Agent: Reads state["generated_recipe"] (the updated one)
    Dietician Agent->>Session: Write *updated* feedback to state["diet_feedback"]
    Dietician Agent-->>-Loop Agent: Return results
    Loop Agent->>Loop Agent: Check Iteration Count (Iteration 2 done, max_iterations reached)
    Loop Agent-->>-Runner: Return combined results
    Runner->>Runner: Save Session
    Runner-->>-User: Deliver final output (e.g., the final recipe from state)
```

In this diagram:

1.  The **[Runner](04_runner_.md)** loads the [Session](05_session__.md) and calls the `LoopAgent`.
2.  The `LoopAgent` starts its loop.
3.  In the first iteration, `Recipe Agent` runs, writes the initial recipe to state. Then `Dietician Agent` runs, reads the recipe, writes feedback to state.
4.  The loop continues to the second iteration.
5.  In the second iteration, `Recipe Agent` runs again. This time, its instruction guides its [Model (LLM)](02_model__llm__.md) to read the feedback from state and generate an improved recipe, overwriting the previous value in `"generated_recipe"` in the state. Then `Dietician Agent` reviews this *new* recipe and updates the feedback in state.
6.  After two iterations, the `LoopAgent` stops.
7.  The `LoopAgent` finishes, and the **[Runner](04_runner_.md)** saves the final state of the **[Session](05_session__.md)**. The final result (the refined recipe) is available in the session state under `"generated_recipe"`.

Loop composition is essential for tasks that require multiple passes or iterative improvement, leveraging the shared **[Session](05_session__.md)** state to carry information across iterations.

## Summary of Agent Composition Types

| Composition Type | Description                                   | Execution Flow                        | Primary Use Case                            | Key Benefit         |
| :--------------- | :-------------------------------------------- | :------------------------------------ | :------------------------------------------ | :------------------ |
| **Sequential**   | Agents execute one after another in order.    | `Agent A -> Agent B -> Agent C`       | Tasks with dependencies; multi-step processes | Ordered workflow    |
| **Parallel**     | Agents execute simultaneously.                | `Agent A` &<br>`Agent B` &<br>`Agent C` | Independent tasks; concurrent data gathering  | Speed/Efficiency    |
| **Loop**         | A set of agents repeats execution.            | `[Agent A -> Agent B] x N times`      | Iterative refinement; processing lists      | Repetition/Refinement |

## Beyond Simple Composition

It's important to note that these composition types can be nested! A `SequentialAgent` could have a `ParallelAgent` as one of its sub-agents. A `LoopAgent` could loop over a `SequentialAgent`. This allows you to build complex, hierarchical workflows tailored to intricate problems.

For example, a "Trip Planning Agent" might be a `SequentialAgent` where one step is a `ParallelAgent` that simultaneously looks up flights, hotels, and local events.

## In Summary

Agent composition is the key to moving beyond simple, single-turn interactions and building robust, multi-step AI applications. By combining simpler **[Agents](01_agent_.md)** using **Sequential**, **Parallel**, and **Loop** compositions, you can design sophisticated workflows that break down complex problems into manageable, coordinated tasks. The **[Session](05_session__.md)** plays a vital role in these compositions, acting as the shared memory and state store that allows agents to pass information and maintain context across steps and iterations, all orchestrated by the **[Runner](04_runner_.md)**.

This chapter concludes our exploration of the fundamental concepts behind building applications with `google-adk-docker-model-runner`. You now have a solid understanding of the core components and how they fit together to create intelligent, modular workflows.

---
