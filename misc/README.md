# Misc

Notes, diagrams and images made from three course documents.

## Notebooks

| File | Source document | What it holds |
|---|---|---|
| `LangChain_Content.ipynb` | Langchain Final Content.pdf | LangChain parts, agents, static and dynamic models, tools, the ReAct loop, `invoke`/`stream`/`batch`, structured output, LangGraph and LangSmith. |
| `A2A_Protocol_Content.ipynb` | A2A Procotocol Final content.pdf | The Agent2Agent protocol: agent cards, tasks, the three transports, the MCP and A2A layers, four use cases, and the FastAPI demo code. |
| `AgenticAI_MCP_Lectures_22_24.ipynb` | Agentic AI_Lectures_22_23_24_Uploaded Final Content.pdf | The Model Context Protocol: host, client and server, the two layers, the four JSON-RPC examples, server and client features, and the seven attacks. |

Each notebook holds the code and the slide content of its document. Each one ends with a
"Coverage of every slide" table.

## Diagrams

| File | Comes from | Images |
|---|---|---|
| [`diagrams.md`](diagrams.md) | `LangChain_Content.ipynb` | 10 diagrams |
| [`diagrams_a2a.md`](diagrams_a2a.md) | `A2A_Protocol_Content.ipynb` | 13 diagrams |
| [`diagrams_mcp.md`](diagrams_mcp.md) | `AgenticAI_MCP_Lectures_22_24.ipynb` | 21 diagrams |

Each diagram page has a short explanation from the slides, then a PNG image, then the Mermaid
code. The PNG files are in [`diagrams/`](diagrams/), so they show with no Mermaid viewer.

The source of each image is the Mermaid code in the same page. To change a picture, edit the code,
then render it again.

## Note

The PDFs give no API keys. The code cells in the notebooks need your own keys before they run.
