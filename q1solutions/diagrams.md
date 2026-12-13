# LangChain Diagrams

All diagrams from the notebook. Paste a block into any Mermaid renderer (GitHub, VS Code, mermaid.live).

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

```mermaid
flowchart LR
    S((START)) --> M[Model node<br/>calls the LLM]
    M -->|tool call requested| T[Tools node<br/>runs the tool]
    T --> M
    M -->|final answer| E((END))
    MW[Middleware<br/>wrap_model_call / wrap_tool_call] -.-> M
    MW -.-> T
```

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

```mermaid
flowchart LR
    START((START)) --> N[mock_llm node]
    N --> END((END))
```

```mermaid
flowchart LR
    D[Develop locally] --> T[Trace requests]
    T --> E[Evaluate outputs]
    E --> P[Test prompts]
    P --> DEP[Deploy]
    DEP --> MON[Monitor in production]
    MON --> E
```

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

```mermaid
flowchart LR
    RT["runtime: ToolRuntime"] --> ST["state<br/>messages, counters, custom fields"]
    RT --> CT["context<br/>user id, session, config"]
    RT --> SR["store<br/>long-term memory"]
    RT --> SW["stream_writer<br/>custom updates"]
    RT --> CF["config<br/>RunnableConfig"]
    RT --> ID["tool_call_id"]
```
