# Day 5 – Memory and RAG

Part of the Agentic AI Workshop. In this task I gave my Sweet Crumbs bakery agent **conversation memory** and a **searchable knowledge base (RAG)**, then did the same for my StyleHub agent.

## What I built

- **Conversation memory:** added `InMemorySaver()` as the checkpointer and passed a `thread_id` with every message, so each customer has a separate chat history.
- **Knowledge base:** stored the bakery's FAQs and policies in a ChromaDB collection, one fact per chunk.
- **RAG tool:** `search_faq()` finds the 3 policies closest in meaning to the question. The agent answers only from those, or says "I'll check with the owner."
- **Chunking:** tried different chunk sizes to see why one idea per chunk works best.
- **Tests:** added policy questions to `tests.csv` and checked the pass rate.
- **StyleHub:** wrote 17 StyleHub facts, made a `search_stylehub()` tool, and built a StyleHub agent with memory and its own tests.

## Agent tools

| Tool | What it does |
|---|---|
| `get_price` | Price for a menu item and quantity |
| `is_open` | Opening hours for a day |
| `log_order` | Checks the order with Pydantic and saves it to Google Sheets |
| `search_faq` | Searches the bakery policies (RAG) |
| `stylehub_calculate_total` | StyleHub product total |
| `search_stylehub` | Searches the StyleHub policies (RAG) |

## Tech used

- Python, Google Colab
- LangChain + LangGraph (`create_agent`, `InMemorySaver`)
- Gemini (`langchain-google-genai`)
- ChromaDB
- Pydantic
- Google Sheets (`gspread`)

## How to run

1. Open `TASK_5.ipynb` in Google Colab.
2. Add your Gemini API key in Colab Secrets as `GEMINI_API_KEY`.
3. Make sure the **Sweet Crumbs Orders** Google Sheet from Day 4 exists.
4. Runtime → Run all.

## What I learned

- A `thread_id` keeps every customer's conversation separate.
- Embeddings let the agent find facts by meaning, not just by matching words.
- Sending only the relevant facts is cheaper and gives more focused answers than putting everything in the prompt.
- Letting the agent say "I'll check with the owner" stops it from making answers up.

> Note: `InMemorySaver` and `chromadb.Client()` keep everything in memory, so it is cleared when the runtime restarts.
