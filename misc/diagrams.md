# LangChain Diagrams

Diagrams for the LangChain, agents and LangGraph slides. Each diagram has a short explanation from the slides and a PNG image in [misc/diagrams/](diagrams/). The Mermaid code stays below each image, so you can edit it.

| # | Diagram | PNG |
|---|---|---|
| 1 | Diagram 1 — Where each part sits | [`langchain_01_where_each_part_sits.png`](diagrams/langchain_01_where_each_part_sits.png) |
| 2 | Diagram 2 — Agent runtime as a graph | [`langchain_02_agent_runtime_as_a_graph.png`](diagrams/langchain_02_agent_runtime_as_a_graph.png) |
| 3 | Diagram 3 — Core components in one picture | [`langchain_03_core_components_in_one_picture.png`](diagrams/langchain_03_core_components_in_one_picture.png) |
| 4 | Diagram 4 — Static and dynamic model choice | [`langchain_04_static_and_dynamic_model_choice.png`](diagrams/langchain_04_static_and_dynamic_model_choice.png) |
| 5 | Diagram 5 — ReAct loop | [`langchain_05_react_loop.png`](diagrams/langchain_05_react_loop.png) |
| 6 | Diagram 6 — invoke, stream, batch | [`langchain_06_invoke_stream_batch.png`](diagrams/langchain_06_invoke_stream_batch.png) |
| 7 | Diagram 7 — Hello-world LangGraph | [`langchain_07_hello_world_langgraph.png`](diagrams/langchain_07_hello_world_langgraph.png) |
| 8 | Diagram 8 — LangSmith workflow | [`langchain_08_langsmith_workflow.png`](diagrams/langchain_08_langsmith_workflow.png) |
| 9 | Diagram 9 — Tool anatomy | [`langchain_09_tool_anatomy.png`](diagrams/langchain_09_tool_anatomy.png) |
| 10 | Diagram 10 — What ToolRuntime gives you | [`langchain_10_what_toolruntime_gives_you.png`](diagrams/langchain_10_what_toolruntime_gives_you.png) |

---

## Diagram 1 — Where each part sits

The application uses LangChain parts, LangGraph runs the steps, LangSmith traces them, and the model connects to OpenAI, Anthropic, Google or a local Ollama model.

![Diagram 1 — Where each part sits](diagrams/langchain_01_where_each_part_sits.png)

```mermaid
flowchart TB
    App[Your application]
    subgraph LC[LangChain]
        A[Agents]
        M[Models]
        T[Tools]
        Mem[Memory / Store]
    end
    LG[LangGraph<br/>orchestration runtime]
    LS[LangSmith<br/>debug, trace, evaluate]
    P1[OpenAI]
    P2[Anthropic]
    P3[Google]
    P4[Ollama local]

    App --> LC
    LC --> LG
    LG --> LS
    M --> P1
    M --> P2
    M --> P3
    M --> P4
```

## Diagram 2 — Agent runtime as a graph

create_agent builds a LangGraph graph. The model node calls the LLM, the tools node runs a tool, and middleware can change either step.

![Diagram 2 — Agent runtime as a graph](diagrams/langchain_02_agent_runtime_as_a_graph.png)

```mermaid
flowchart LR
    S((START)) --> M[Model node<br/>calls the LLM]
    M -->|tool call requested| T[Tools node<br/>runs the tool]
    T --> M
    M -->|final answer| E((END))
    MW[Middleware<br/>wrap_model_call / wrap_tool_call] -.-> M
    MW -.-> T
```

## Diagram 3 — Core components in one picture

The seven parts of LangChain: agents, models, messages, tools, short-term memory, streaming and structured response.

![Diagram 3 — Core components in one picture](diagrams/langchain_03_core_components_in_one_picture.png)

```mermaid
flowchart LR
    AG[Agent<br/>model + tools + loop]
    MD[Model<br/>reasoning engine]
    MS[Messages<br/>system, user, assistant, tool]
    TL[Tools<br/>actions]
    MEM[Short-term memory<br/>state in the loop]
    ST[Streaming<br/>chunks live]
    SR[Structured response<br/>answer in a schema]

    AG --> MD
    AG --> TL
    AG --> MEM
    MD --> MS
    TL --> MS
    AG --> ST
    AG --> SR
```

## Diagram 4 — Static and dynamic model choice

A static model is fixed when you build the agent. A dynamic model comes from middleware, which picks a cheaper or a stronger model at runtime.

![Diagram 4 — Static and dynamic model choice](diagrams/langchain_04_static_and_dynamic_model_choice.png)

```mermaid
flowchart TB
    subgraph Static
        C1[create_agent] --> M1[gpt-5 fixed]
    end
    subgraph Dynamic
        C2[create_agent] --> MW[wrap_model_call middleware]
        MW --> Q{messages > 10 ?}
        Q -->|yes| A1[gpt-4o advanced]
        Q -->|no| A2[gpt-4o-mini basic]
    end
```

## Diagram 5 — ReAct loop

The agent gives a short reason, calls a tool, reads the result, and repeats until it can answer. The slides use a headphone search as the example.

![Diagram 5 — ReAct loop](diagrams/langchain_05_react_loop.png)

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent (model)
    participant T as Tools
    U->>A: Find popular wireless headphones and check stock
    A->>A: Reasoning: popularity is time-sensitive
    A->>T: search_products("wireless headphones")
    T-->>A: 5 products, top WH-1000XM5
    A->>A: Reasoning: confirm availability
    A->>T: check_inventory("WH-1000XM5")
    T-->>A: 10 units in stock
    A->>A: Reasoning: I can answer now
    A-->>U: WH-1000XM5, 10 units in stock
```

## Diagram 6 — invoke, stream, batch

invoke returns one message, stream returns many chunks that add up to one message, and batch sends many requests in parallel.

![Diagram 6 — invoke, stream, batch](diagrams/langchain_06_invoke_stream_batch.png)

```mermaid
flowchart LR
    subgraph invoke
        I1[1 request] --> I2[1 AIMessage]
    end
    subgraph stream
        S1[1 request] --> S2[AIMessageChunk x N]
        S2 --> S3[sum the chunks]
    end
    subgraph batch
        B1[3 requests] --> B2[parallel workers] --> B3[3 responses]
    end
```

## Diagram 7 — Hello-world LangGraph

Two nodes and two edges: START goes to the mock model node, and the model node goes to END.

![Diagram 7 — Hello-world LangGraph](diagrams/langchain_07_hello_world_langgraph.png)

```mermaid
flowchart LR
    START((START)) --> N[mock_llm node]
    N --> END((END))
```

## Diagram 8 — LangSmith workflow

Develop locally, trace, evaluate, test prompts, deploy, then monitor in production.

![Diagram 8 — LangSmith workflow](diagrams/langchain_08_langsmith_workflow.png)

```mermaid
flowchart LR
    D[Develop locally] --> T[Trace requests]
    T --> E[Evaluate outputs]
    E --> P[Test prompts]
    P --> DEP[Deploy]
    DEP --> MON[Monitor in production]
    MON --> E
```

## Diagram 9 — Tool anatomy

The function, its docstring and its schema are wrapped by @tool and given to the model. The model can then call the tool.

![Diagram 9 — Tool anatomy](diagrams/langchain_09_tool_anatomy.png)

```mermaid
flowchart TB
    F["Function<br/>get_weather(location, units)"] --> TL["@tool wrapper"]
    D["Docstring<br/>becomes the description"] --> TL
    S["Schema<br/>Pydantic or JSON"] --> TL
    TL --> B["bind_tools / create_agent"]
    B --> M["Chat model sees name, description, schema"]
    M --> Q{"Model wants the tool?"}
    Q -->|yes| R["Call the function with arguments"]
    R --> O["ToolMessage result"]
    O --> M
    Q -->|no| A["Final answer"]
```

## Diagram 10 — What ToolRuntime gives you

A tool can read the state, the context, the store, the stream writer, the config and the tool call ID.

![Diagram 10 — What ToolRuntime gives you](diagrams/langchain_10_what_toolruntime_gives_you.png)

```mermaid
flowchart LR
    RT["runtime: ToolRuntime"] --> ST["state<br/>messages, counters, custom fields"]
    RT --> CT["context<br/>user id, session, config"]
    RT --> SR["store<br/>long-term memory"]
    RT --> SW["stream_writer<br/>custom updates"]
    RT --> CF["config<br/>RunnableConfig"]
    RT --> ID["tool_call_id"]
```

