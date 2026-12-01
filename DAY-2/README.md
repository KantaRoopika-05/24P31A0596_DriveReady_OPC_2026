# AI Agents Workshop – Day 2

## Prompts, Memory and Python for AI Agents

This repository contains my Day 2 practical work from the AI Agents Workshop. The focus is on understanding how prompts, conversation memory, and Python concepts help build AI-powered chatbots.

## Topics Covered

1. **Messages and Roles** – Understanding system, user, and assistant messages.
2. **System Prompts** – Using Role, Facts, Rules, and Format.
3. **Few-Shot Prompting** – Teaching the model through examples.
4. **JSON Output** – Extracting structured information from AI responses.
5. **Memory by Hand** – Maintaining conversation history and trimming old messages.
6. **Python Dictionaries and JSON** – Storing and processing structured data.
7. **Functions and Type Hints** – Writing reusable Python functions.
8. **Decorators** – Extending function behaviour.
9. **Try/Except** – Handling errors gracefully.

## Practical Experiments

- Experiment 1: Removing and restoring prompt rules.
- Few-shot classification for customer messages.
- Extracting customer order details in JSON format.
- Testing conversation memory by limiting chat history.
- Building a chatbot for a clothing store.

## Final Project: StyleHub Clothing Store Chatbot

Built a simple AI-powered customer support chatbot for a fictional clothing store called **StyleHub**.

### Features

- Displays available clothing products and prices.
- Answers customer questions about products.
- Uses a system prompt to guide chatbot behaviour.
- Calculates product prices using a Python function.
- Maintains conversation history using memory.
- Handles errors using try/except.

### Product Catalogue

| Product | Price |
|---|---:|
| T-shirts | ₹399 |
| Jeans | ₹999 |
| Kurtis | ₹699 |
| Dresses | ₹1,299 |
| Shirts | ₹799 |

## Technologies Used

- Python
- Google Colab
- Gemini API
- JSON

## How to Run

1. Open the notebook in Google Colab.
2. Add your Gemini API key to Colab Secrets as `GEMINI_API_KEY`.
3. Enable notebook access to the secret.
4. Run the setup cell.
5. Execute the remaining cells in order.
6. Test the StyleHub chatbot with your own messages.

## Learning Outcome

Through this assignment, I learned how to design effective system prompts, provide examples to AI models, extract structured data, maintain conversation memory, and use Python concepts to build a simple AI-powered chatbot.

---

**Workshop:** AI Agents Workshop – Day 2  
**Project:** StyleHub Clothing Store Chatbot  
**Status:** Completed
