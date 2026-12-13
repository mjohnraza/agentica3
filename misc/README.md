# Notes from the three course PDFs

This folder holds one notebook per course document. A notebook holds three things
only:

1. the slides' text and tables, in slide order,
2. every code block from the slides,
3. one short "Inference from the slides" note for each code block.

The note quotes the slide line and then says what the code takes in, what it
does, and what it gives back. The notebooks hold no diagrams, no Mermaid and no
other commentary.

| Notebook | Source document | What the code covers |
|---|---|---|
| `LangChain_Content.ipynb` | Langchain Final Content.pdf | LangChain: install, agents, models, tools, ReAct, LangGraph, LangSmith, tool schemas and runtime. |
| `A2A_Protocol_Content.ipynb` | A2A Procotocol Final content.pdf | A2A: agent cards, tasks, transports, A2A with MCP, and the FastAPI healthcare demo. |
| `AgenticAI_MCP_Lectures_22_24.ipynb` | Agentic AI_Lectures_22_23_24_Uploaded Final Content.pdf | MCP: host, client, server, transports, JSON-RPC examples, security threats and defenses, and the `healthcare_agents` demo code. |

The notebooks were not run. The PDFs have no API keys, so the model cells need
`OPENAI_API_KEY` or `ANTHROPIC_API_KEY` before you execute them.

In `AgenticAI_MCP_Lectures_22_24.ipynb`, the JSON-RPC examples and the protocol
pseudo code are in text cells, as they are in the slides. Only the demo code in
Section 12 is in code cells. Both the A2A and the MCP notebook hold this demo,
and it needs a running server before you call the client.

Three small code faults in the PDFs are fixed in the code: a missing quote pair
in the LangChain model list, a `resolve_path` line in `patient_data_agent.py`,
and a missing final `raise` in `alert_agent.py`.
