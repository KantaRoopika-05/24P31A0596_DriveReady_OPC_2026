# Day 3 – Your First AI Agent with LangChain

## Overview
This project is part of my AI Agents Workshop. On Day 3, I explored the fundamentals of AI agents and learned how to build LLM-powered applications using **LangChain and Google Gemini** in Google Colab.

## Topics Covered
- Chatbot vs AI Agent
- Four components of an AI Agent: Brain, Instructions, Tools, and Memory
- Agent Loop: Think → Act → Observe → Repeat
- Traditional AI, Generative AI, and Agentic AI
- Introduction to LangChain
- LangChain Models, Prompt Templates, and Chains
- Testing AI assistants using CSV files
- Python functions, type hints, and docstrings

## Practical Implementations

### 1. Sweet Crumbs Home Bakery Assistant
Built a bakery chatbot using LangChain and Gemini.

**Features:**
- Provides product prices.
- Answers questions about eggless cakes.
- Remembers conversation history.
- Follows predefined business rules.

**Test Result:** 5/5 tests passed (100%).

### 2. StyleHub Clothing Assistant
Created a shopping assistant for a clothing store using a custom system prompt.

**Product Catalogue:**

| Product | Price |
|---|---:|
| T-shirts | ₹399 |
| Jeans | ₹999 |
| Kurtis | ₹699 |
| Dresses | ₹1299 |
| Shirts | ₹799 |

**Features:**
- Product price lookup.
- Multiple-item price calculation.
- Handles products outside the catalogue.
- Uses predefined instructions to avoid inventing information.

Created automated test cases to evaluate the assistant and improved its prompt for accurate calculations.

### 3. LangChain Agent
Explored the `create_agent()` function and created a basic LangChain agent using Gemini.

### 4. Python Functions
Implemented reusable functions with type hints and docstrings:
- `get_price(item: str)` – Retrieves the product price.
- `calculate_total(item: str, quantity: int = 1)` – Calculates the total cost.

Verified product lookup, quantity calculation, and error handling.

## Technologies Used
- Python
- Google Colab
- Google Gemini API
- LangChain
- CSV
- JSON

## Key Learnings
- Understood the basic architecture of AI agents.
- Learned to create reusable prompts and LangChain chains.
- Implemented conversation memory.
- Built and tested domain-specific AI assistants.
- Learned how Python functions can be used as building blocks for AI agents.

## Conclusion
Day 3 helped me understand how to move from simple LLM-based chatbots towards agent-based applications using LangChain. I gained practical experience in prompt engineering, memory, automated testing, and reusable Python functions.

---
**Learning Journey:** AI Agents Workshop – Day 3
