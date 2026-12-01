# Day 6 – Workflows, Planning and LangGraph

Part of the Agentic AI Workshop. In this task I built a **router workflow** that sorts every customer message and sends it to the right path. I wrote it in plain Python first, then rebuilt it in **LangGraph** with focused agents inside each path.

## What I built

- **Intent classifier:** uses structured output with `Literal["order", "faq", "other"]` so the model can only pick one of three intents.
- **Plain Python router:** classify once, then route with if/elif/else.
- **LangGraph router:**
  - State: `BakeryState` (message, intent, reply)
  - Nodes: `classify`, `faq`, `order`, `other`
  - A conditional edge after `classify` picks the next node
  - Drew the graph with `draw_mermaid_png()` and watched each step with `stream()`
- **Agents inside the workflow:**
  - faq agent with `search_faq`, `get_price`, `is_open` (it cannot save orders)
  - order agent with `get_price`, `log_order`
- **StyleHub router:** 4 paths (price, order, policy, other), each tested with real messages.

## Workflow

```
START → classify → (order | faq | other) → END
```

StyleHub:

```
START → classify → (price | order | policy | other) → END
```

## Tech used

- Python, Google Colab
- LangChain + LangGraph (`StateGraph`, `add_conditional_edges`, `create_agent`)
- Gemini (`langchain-google-genai`)
- ChromaDB
- Pydantic
- Google Sheets (`gspread`)

## How to run

1. Open `TASK_6.ipynb` in Google Colab.
2. Add your Gemini API key in Colab Secrets as `GEMINI_API_KEY`.
3. Make sure the **Sweet Crumbs Orders** Google Sheet from Day 4 exists.
4. Runtime → Run all.

## What I learned

- A workflow fixes the path; an agent chooses its own steps. The best setup uses a workflow outside and agents inside.
- Planning styles: Chain-of-Thought, ReAct and Plan-and-Execute.
- In LangGraph every node reads the shared state and returns only the keys it changes.
- `stream()` shows exactly which step went wrong when a message is routed to the wrong path.
- Giving each agent fewer tools means fewer mistakes.

> Note: this graph has no memory yet. Each message is handled on its own.
