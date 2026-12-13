# misc

Code workbooks made from the Agentic AI lecture slides.

Each notebook holds every code block from one deck, in slide order. Each block has
an explanation cell after it that says what the code does and what the slide leaves
implicit.

| Notebook | Deck |
| --- | --- |
| `mcp_lectures_22_24_code.ipynb` | Lectures 22-24: MCP protocols |
| `langchain_lecture_code.ipynb` | LangChain framework |
| `a2a_lecture_code.ipynb` | A2A protocol |

## Checks

The blocks were checked for syntax only: `ast.parse` for Python, `json.loads` for the
protocol messages, `bash -n` for the install block. No code was run against a model,
an API key or a server.
