# Day 1 – How LLMs Work and Your First API Call

This repository contains my completed Google Colab notebook for **Day 1 of the AI Agents Workshop – Level 1 Fundamentals**.

## Overview

The notebook explores the fundamentals of Large Language Models (LLMs) and demonstrates how to make a first API call using Python, Google Colab, and the Gemini API.

## Topics Covered

1. Why AI is widely used today: APIs and AI-powered applications
2. What a Large Language Model (LLM) does: next-token prediction
3. Tokens: how text is measured and how token usage relates to cost and limits
4. Temperature: how it affects response variation and creativity
5. No memory: why separate API calls do not automatically remember earlier messages
6. Context window: the amount of information a model can process in one call
7. Hallucinations: why an AI model may produce unsupported information
8. The role of an AI engineer
9. Making a first API call from Google Colab

## Practical Work Completed

- Connected to the Gemini API from Google Colab.
- Stored the API key in **Colab Secrets** instead of hardcoding it in the notebook.
- Made a first API request and displayed the model's response.
- Built a simple customer-support assistant for the Sweet Crumbs Home Bakery case study.
- Compared tagline generations at temperature values `0.2` and `1.2`.
- Tested how the assistant responds when business facts are removed.
- Tested memory across separate API calls and with conversation history included.
- Compared token usage for English and Telugu prompts.
- Created a sample customer-support assistant for an online clothing store using business facts and response rules.

## Tools and Technologies

- Python
- Google Colab
- Google Gemini API
- `google-genai` Python SDK
- Colab Secrets for API-key management

## Example API Setup

The notebook retrieves the API key from Colab Secrets. The actual key is not stored in the source code.

```python
from google.colab import userdata
from google import genai

api_key = userdata.get("GEMINI_API_KEY")
client = genai.Client(api_key=api_key)

response = client.models.generate_content(
    model="gemini-3.5-flash-lite",
    contents="Tell me a funny joke."
)

print(response.text)
```

Before running the notebook, add your own Gemini API key to Colab Secrets with the name `GEMINI_API_KEY` and enable notebook access. **Never commit an actual API key to GitHub.**

## Experiment Observations

- At temperature `0.2`, the tagline responses were relatively consistent.
- At temperature `1.2`, the responses showed more variation and creativity.
- Without the business facts, the assistant did not have reliable information about delivery to Kakin
