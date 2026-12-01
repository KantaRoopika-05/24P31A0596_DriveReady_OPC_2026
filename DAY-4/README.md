# Day 4 – Tools, Structured Output and Google Sheets

## Overview

This project is part of the AI Agents Workshop – Day 4. It focuses on building AI agents that can use Python tools, validate structured data using Pydantic, and save customer orders directly into Google Sheets.

The implementation uses **Gemini and LangChain** with the Sweet Crumbs Home Bakery case study.

## Technologies Used

- Python
- Google Colab
- Gemini API
- LangChain
- Pydantic
- Google Sheets
- gspread

## Part 1: Sweet Crumbs Home Bakery

Built an AI-powered bakery assistant with three tools.

### Tools Implemented

| Tool | Description |
|---|---|
| `get_price()` | Checks menu prices and calculates totals |
| `is_open()` | Checks bakery opening hours |
| `log_order()` | Validates and saves customer orders |

### Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Pydantic Order Model

Created an `Order` model to validate:
- Customer name
- Cake item
- Quantity
- Pickup date
- Eggless preference

### AI Agent

Used LangChain's `create_agent()` to connect the Gemini model with the three tools.

The agent can:
- Check product prices.
- Check opening hours.
- Collect customer order details.
- Validate orders.
- Save confirmed orders to Google Sheets.

### Testing

Tested the agent with customer queries involving:
- Sunday opening hours.
- Chocolate cake price calculation.
- Unavailable products such as donuts.
- Order details and validation.

## Part 2: StyleHub – Own Business Practical

Applied the same concepts to a clothing store named **StyleHub**.

### Product Catalogue

| Product | Price |
|---|---:|
| T-shirt | ₹399 |
| Jeans | ₹999 |
| Kurti | ₹699 |
| Dress | ₹1,299 |
| Shirt | ₹799 |

### Tools Implemented

- `stylehub_get_price()` – Retrieves product prices.
- `stylehub_calculate_total()` – Calculates the total cost.
- `log_stylehub_order()` – Saves customer orders to Google Sheets.

### Structured Output

Created a `StyleHubOrder` Pydantic model with:
- Customer name
- Product
- Quantity

Used LangChain's `with_structured_output()` to extract structured order information from five customer messages.

### Tool Naming Experiment

Created a tool named `tool1` with the vague description `does stuff` to examine how tool names and descriptions affect agent tool selection.

## Key Learnings

1. Understanding why AI agents need tools.
2. Creating tools using LangChain's `@tool` decorator.
3. Using function calling to interact with Python functions.
4. Building agents using `create_agent()`.
5. Handling invalid inputs and tool errors.
6. Validating structured data using Pydantic.
7. Extracting structured information using `with_structured_output()`.
8. Connecting Google Colab with Google Sheets using `gspread`.
9. Saving customer orders automatically.

## Conclusion

Day 4 provided practical experience in developing tool-enabled AI agents, validating customer information, and integrating Google Sheets for automated data storage.

The workshop demonstrated how an AI assistant can move beyond generating text and perform useful actions through Python tools and external services.
