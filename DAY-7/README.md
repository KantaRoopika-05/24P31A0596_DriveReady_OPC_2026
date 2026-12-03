
# 🧁 AI-Powered Bakery Order Management System

An intelligent bakery order management workflow built using **Python and LangGraph**, featuring order validation, automatic price calculation, human-in-the-loop owner approval, and CSV-based order storage.

## 📌 Project Overview

The AI-Powered Bakery Order Management System automates the process of handling customer orders in a bakery.

It validates customer details, checks the selected bakery item, calculates the total price, and pauses the workflow for owner approval before confirming the order.

Only approved orders are saved to the order database (CSV file). Rejected orders are not stored.

## 🎯 Features

- **Order Management:** Accepts customer details and bakery orders.
- **Order Validation:** Uses Pydantic to validate customer information, item selection, and quantity.
- **Automatic Price Calculation:** Calculates the total bill based on item price and quantity.
- **Human-in-the-Loop Approval:** Requests owner approval before confirming orders.
- **Conditional Workflow:** Routes approved orders to operations and rejected orders to the decline process.
- **CSV Storage:** Saves approved orders in a CSV file.
- **Order Tracking:** Displays previously saved orders using Pandas.
- **Workflow State Management:** Uses LangGraph checkpointing to maintain workflow state.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangGraph | Workflow orchestration |
| Pydantic | Data validation |
| Pandas | Displaying order records |
| CSV | Order storage |
| InMemorySaver | Workflow checkpointing |
| Google Colab | Development environment |

## 🍰 Bakery Menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## ⚙️ Workflow Architecture

1. **Customer Order:** Customer order details are provided.
2. **Sales & Support:** Validates the order and calculates the total price.
3. **Owner Approval:** Workflow pauses and waits for the owner's decision.
4. **Conditional Routing:**
   - If approved → Operations node.
   - If rejected → Decline node.
5. **Operations:** Saves the approved order in the CSV file and generates a confirmation message.
6. **Decline:** Generates a rejection message without saving the order.

## 📂 Project Structure

```text
Bakery-Order-Management/
│
├── task_7.ipynb
├── orders.csv
└── README.md
```

## 🚀 Installation and Execution

### Step 1: Install Dependencies

```bash
pip install -U langgraph langchain langchain-groq pydantic python-dotenv pandas
```

### Step 2: Open the Notebook

Upload `task_7.ipynb` to Google Colab.

### Step 3: Execute the Cells

Run the notebook cells sequentially to initialize the workflow, define the bakery menu, validate orders, and compile the LangGraph.

### Step 4: Place an Order

Provide customer details such as:

- Customer name
- Bakery item
- Quantity
- Pickup date
- Eggless preference

### Step 5: Owner Approval

The workflow asks the owner to approve or reject the order.

```text
Owner, approve this order? (yes/no):
```

### Step 6: View Saved Orders

Approved orders are stored in `orders.csv` and can be viewed using Pandas.

## 🧪 Test Cases

- Valid customer order.
- Invalid bakery item.
- Zero quantity validation.
- Owner-approved order.
- Owner-rejected order.
- CSV order storage and retrieval.

## 💡 Future Enhancements

- Integrate an L
