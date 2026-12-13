# Misc

Notes made from three course documents.

## Notebooks

| File | Source document | What it holds |
|---|---|---|
| `LangChain_Content.ipynb` | Langchain Final Content.pdf | LangChain parts, agents, static and dynamic models, tools, the ReAct loop, `invoke`/`stream`/`batch`, structured output, LangGraph and LangSmith. |
| `A2A_Protocol_Content.ipynb` | A2A Procotocol Final content.pdf | The Agent2Agent protocol: agent cards, tasks, the three transports, the MCP and A2A layers, four use cases, and the FastAPI demo code. |
| `AgenticAI_MCP_Lectures_22_24.ipynb` | Agentic AI_Lectures_22_23_24_Uploaded Final Content.pdf | The Model Context Protocol: host, client and server, the two layers, the four JSON-RPC examples, server and client features, and the seven attacks. |

The notebooks have no pictures. Each code cell has a short block, "What the code does — from the
slides", that gives the reason for the code and quotes the slide text. Each notebook ends with a
"Coverage of every slide" table.

## Diagrams

The pictures are on three separate pages. Each page has a short explanation, a PNG image and the
Mermaid code.

| Page | Comes from | Images |
|---|---|---|
| [`diagrams.md`](diagrams.md) | the LangChain slides | 10 |
| [`diagrams_a2a.md`](diagrams_a2a.md) | the A2A slides | 13 |
| [`diagrams_mcp.md`](diagrams_mcp.md) | the MCP slides (lectures 22 to 24) | 21 |

The PNG files are in [`diagrams/`](diagrams/), so they show with no Mermaid viewer. To change a
picture, edit the Mermaid code on its page and render it again.

## Note

The PDFs give no API keys. The code cells in the notebooks need your own keys before they run.
