# A2A Protocol Diagrams

All diagrams from the notebook. Paste a block into any Mermaid renderer (GitHub, VS Code, mermaid.live).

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

```mermaid
flowchart LR
    CL[Client agent]
    CL -->|JSON-RPC 2.0| S[A2A Server<br/>AgentCard URL]
    CL -->|gRPC| S
    CL -->|HTTP+JSON REST| S
    S --> L[Task and message logic]
```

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

```mermaid
flowchart LR
    R[A2A Client]
    R -->|POST /agents/register| REG[AGENTS dict<br/>in memory]
    R -->|GET /agents| REG
    REG -->|name, description, endpoint| R
    R -->|POST /agents/NAME/run| AG[Agent handler]
    AG -->|Message reply| R
```
