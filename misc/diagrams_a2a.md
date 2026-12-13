# A2A Protocol Diagrams

Diagrams for the A2A protocol slides. Each diagram has a short explanation from the slides and a PNG image in [misc/diagrams/](diagrams/). The Mermaid code stays below each image, so you can edit it.

| # | Diagram | PNG |
|---|---|---|
| 1 | Diagram 1 — Where A2A sits | [`a2a_01_where_a2a_sits.png`](diagrams/a2a_01_where_a2a_sits.png) |
| 2 | Diagram 2 — A2A, ACP and agent frameworks: who does what | [`a2a_02_a2a_acp_and_agent_frameworks_who_does_what.png`](diagrams/a2a_02_a2a_acp_and_agent_frameworks_who_does_what.png) |
| 3 | Diagram 3 — A2A components | [`a2a_03_a2a_components.png`](diagrams/a2a_03_a2a_components.png) |
| 4 | Diagram 4 — Task life cycle | [`a2a_04_task_life_cycle.png`](diagrams/a2a_04_task_life_cycle.png) |
| 5 | Diagram 5 — One task, many parts | [`a2a_05_one_task_many_parts.png`](diagrams/a2a_05_one_task_many_parts.png) |
| 6 | Diagram 6 — One server, three transports | [`a2a_06_one_server_three_transports.png`](diagrams/a2a_06_one_server_three_transports.png) |
| 7 | Diagram 7 — The 5 layers | [`a2a_07_the_5_layers.png`](diagrams/a2a_07_the_5_layers.png) |
| 8 | Diagram 8 — Inside one agent | [`a2a_08_inside_one_agent.png`](diagrams/a2a_08_inside_one_agent.png) |
| 9 | Diagram 9 — Reliability pattern | [`a2a_09_reliability_pattern.png`](diagrams/a2a_09_reliability_pattern.png) |
| 10 | Diagram 10 — Recruitment pipeline | [`a2a_10_recruitment_pipeline.png`](diagrams/a2a_10_recruitment_pipeline.png) |
| 11 | Diagram 11 — A2A and MCP in one picture | [`a2a_11_a2a_and_mcp_in_one_picture.png`](diagrams/a2a_11_a2a_and_mcp_in_one_picture.png) |
| 12 | Diagram 12 — Message flow of the demo | [`a2a_12_message_flow_of_the_demo.png`](diagrams/a2a_12_message_flow_of_the_demo.png) |
| 13 | Diagram 13 — Agent card and registry endpoints | [`a2a_13_agent_card_and_registry_endpoints.png`](diagrams/a2a_13_agent_card_and_registry_endpoints.png) |

---

## Diagram 1 — Where A2A sits

Agents keep their own framework. A2A carries the messages between vendors, and MCP connects each agent to its tools.

![Diagram 1 — Where A2A sits](diagrams/a2a_01_where_a2a_sits.png)

```mermaid
flowchart TB
    U[User]
    subgraph V1[Vendor A / LangChain]
        A1[Email agent]
    end
    subgraph V2[Vendor B / crewAI]
        A2[Logistics agent]
    end
    subgraph V3[Vendor C / custom]
        A3[Billing agent]
    end
    A2A((A2A messaging tier))
    U --> A1
    A1 <--> A2A
    A2A <--> A2
    A2A <--> A3
    A1 -.->|tools| M[MCP servers and tools]
    A2 -.->|tools| M
    A3 -.->|tools| M
```

## Diagram 2 — A2A, ACP and agent frameworks: who does what

crewAI and LangChain work inside one framework. A2A and IBM ACP are open standards that let agents of different vendors talk.

![Diagram 2 — A2A, ACP and agent frameworks: who does what](diagrams/a2a_02_a2a_acp_and_agent_frameworks_who_does_what.png)

```mermaid
flowchart LR
    subgraph ONE["Within one framework (crewAI or LangChain)"]
        W1[agent] --> W2[agent]
        W2 --> W3[agent]
    end
    subgraph MANY["Across vendors (A2A)"]
        X1[agent, vendor A]
        X2[agent, vendor B]
        X3[agent, vendor C]
        X1 <--> X2
        X2 <--> X3
        X3 <--> X1
    end
    ONE -->|need to talk outside| MANY
```

## Diagram 3 — A2A components

The client finds an agent card, sends a message to the server, and the server turns it into a task, messages and artifacts.

![Diagram 3 — A2A components](diagrams/a2a_03_a2a_components.png)

```mermaid
flowchart LR
    C[A2A Client]
    subgraph S[A2A Server]
        EP[Endpoint URL from AgentCard]
        T[Task<br/>id + state]
        MSG[Message<br/>role + parts]
        ART[Artifact<br/>output]
    end
    CARD[(Agent Card<br/>JSON)]
    C -->|1 discover| CARD
    C -->|2 send message| EP
    EP --> T
    T --> MSG
    MSG --> T
    T --> ART
    ART -->|3 result| C
    T -.->|stream / push| C

    subgraph P[Part types]
        P1[TextPart]
        P2[FilePart]
        P3[DataPart]
    end
    MSG --- P
```

## Diagram 4 — Task life cycle

A task has an ID and states: submitted, working, input needed, completed, failed, canceled or rejected.

![Diagram 4 — Task life cycle](diagrams/a2a_04_task_life_cycle.png)

```mermaid
stateDiagram-v2
    [*] --> submitted
    submitted --> working
    working --> input_required
    input_required --> working
    working --> completed
    working --> failed
    working --> canceled
    submitted --> rejected
    completed --> [*]
    failed --> [*]
    canceled --> [*]
    rejected --> [*]
```

## Diagram 5 — One task, many parts

One message can hold a text part, a file part and a data part, so the client can show text, files and interactive elements.

![Diagram 5 — One task, many parts](diagrams/a2a_05_one_task_many_parts.png)

```mermaid
flowchart LR
    M["Message<br/>role, messageId, taskId"]
    M --> T1["TextPart<br/>formatted answer"]
    M --> F1["FilePart<br/>PDF report"]
    M --> D1["DataPart<br/>JSON result"]
    T1 --> R["Client renders it<br/>text, file, widget"]
    F1 --> R
    D1 --> R
```

## Diagram 6 — One server, three transports

JSON-RPC 2.0, gRPC and HTTP+JSON REST all run over HTTP(S). An agent must implement at least one of them.

![Diagram 6 — One server, three transports](diagrams/a2a_06_one_server_three_transports.png)

```mermaid
flowchart LR
    CL[Client agent]
    CL -->|JSON-RPC 2.0| S[A2A Server<br/>AgentCard URL]
    CL -->|gRPC| S
    CL -->|HTTP+JSON REST| S
    S --> L[Task and message logic]
```

## Diagram 7 — The 5 layers

From the user interface down to the tools, with a security layer that protects all of them.

![Diagram 7 — The 5 layers](diagrams/a2a_07_the_5_layers.png)

```mermaid
flowchart TB
    L1["1. User Interface Layer<br/>multimodal output, UX negotiation"]
    L2["2. Agent Management Layer<br/>agent cards, discovery, coordination"]
    L3["3. Core Protocol Layer<br/>A2A + MCP messages, errors"]
    L4["4. Tool Integration Layer<br/>MCP tool calls, JSON schema"]
    L5["5. Security and Authentication<br/>OAuth 2.0, JWT, TLS"]
    L1 --> L2 --> L3 --> L4
    L5 -.->|secures| L1
    L5 -.->|secures| L2
    L5 -.->|secures| L3
    L5 -.->|secures| L4
```

## Diagram 8 — Inside one agent

The A2A module talks to other agents, the core plans, the context manager keeps state, and the MCP module calls tools.

![Diagram 8 — Inside one agent](diagrams/a2a_08_inside_one_agent.png)

```mermaid
flowchart TB
    IN[Request from user or peer agent] --> A2AM[A2A Communication Module]
    A2AM --> CORE[Agent Core<br/>plan and decide]
    CORE --> CTX[Context Manager<br/>session, state, memory]
    CORE --> MCPM[MCP Tool Module]
    MCPM --> TOOLS[External tools and APIs]
    SM[Security Manager] -.->|authZ and authN| A2AM
    SM -.->|tool access| MCPM
    CORE --> OUT[Response / Artifact]
```

## Diagram 9 — Reliability pattern

Retry first, then take a fallback path, then answer in part, and log all of it.

![Diagram 9 — Reliability pattern](diagrams/a2a_09_reliability_pattern.png)

```mermaid
flowchart LR
    R[Request] --> T1["try tool or agent"]
    T1 -->|ok| OK[Result]
    T1 -->|error| RT{retries left?}
    RT -->|yes| B[backoff, retry] --> T1
    RT -->|no| FB[fallback path]
    FB -->|ok| OK
    FB -->|fail| DEG[graceful degradation<br/>partial answer + message]
    T1 -.->|log + trace| MON[Metrics and traces]
```

## Diagram 10 — Recruitment pipeline

Four agents: screening, preparation, scheduling and feedback, with A2A between them and MCP to the tools.

![Diagram 10 — Recruitment pipeline](diagrams/a2a_10_recruitment_pipeline.png)

```mermaid
sequenceDiagram
    participant H as HR system
    participant S as Screening Agent
    participant P as Preparation Agent
    participant I as Scheduling Agent
    participant F as Feedback Agent
    H->>S: new application
    S->>S: MCP resume parser + database
    S->>P: A2A candidate profile
    P->>P: A2A to S + generate questions
    H->>I: interview needed
    I->>I: MCP calendar + email
    I->>F: A2A interview done
    F->>F: MCP feedback forms
    F->>H: summary artifact
```

## Diagram 11 — A2A and MCP in one picture

Agents talk to each other with A2A, and each agent reaches its own tools with MCP.

![Diagram 11 — A2A and MCP in one picture](diagrams/a2a_11_a2a_and_mcp_in_one_picture.png)

```mermaid
flowchart TB
    subgraph Agents
        A1[Agent 1]
        A2[Agent 2]
        A3[Agent 3]
    end
    A1 <-->|A2A| A2
    A2 <-->|A2A| A3
    A3 <-->|A2A| A1
    subgraph Tools
        T1[(Database)]
        T2[(Calendar API)]
        T3[(Knowledge base)]
        T4[(Ticketing)]
    end
    A1 -->|MCP| T1
    A2 -->|MCP| T2
    A2 -->|MCP| T3
    A3 -->|MCP| T4
```

## Diagram 12 — Message flow of the demo

The client asks PatientDataAgent for a vitals check. The heart rate is 110, so the agent builds an alert message for AlertAgent.

![Diagram 12 — Message flow of the demo](diagrams/a2a_12_message_flow_of_the_demo.png)

```mermaid
sequenceDiagram
    participant C as MonitoringSystem (client)
    participant P as PatientDataAgent
    participant A as AlertAgent

    C->>P: POST /agents/PatientDataAgent/run<br/>JSON part: patient P12345, heart_rate 110
    P->>P: heart_rate > 100, so make an alert message
    P-->>C: Message recipient=AlertAgent<br/>issue=high_heart_rate
    Note over C,A: In the PDF, the client gets the alert message.<br/>It must send it to AlertAgent itself.
    C->>A: POST /agents/AlertAgent/run
    A-->>C: "Alert processed for patient P12345, issue: high_heart_rate"
```

## Diagram 13 — Agent card and registry endpoints

Agents register with a name, a description and an endpoint. A client can list them and send a message to one.

![Diagram 13 — Agent card and registry endpoints](diagrams/a2a_13_agent_card_and_registry_endpoints.png)

```mermaid
flowchart LR
    R[A2A Client]
    R -->|POST /agents/register| REG[AGENTS dict<br/>in memory]
    R -->|GET /agents| REG
    REG -->|name, description, endpoint| R
    R -->|POST /agents/NAME/run| AG[Agent handler]
    AG -->|Message reply| R
```

