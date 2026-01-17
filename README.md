# 🛡️ LangGraph Supply Chain Sentinel

> A **Human-in-the-Loop (HITL)** Agentic workflow that combines deterministic database checks with semantic risk analysis to prevent supply chain disasters.

## 📖 The Problem Statement
**Scenario:** You are a logistics manager at a tech company. You urgently need to ship **GPU-X100** units to a client.
**The Failure of Standard Bots:** A standard chatbot checks the database, sees stock is `0` in Taiwan, and blindly places a backorder. It fails to realize that **Super Typhoon Kuna** has closed Taiwanese ports indefinitely.
**The Solution:** We built an intelligent agent using **LangGraph** that:
1.  **Deterministic Step:** Checks internal ERP data (Pandas).
2.  **Semantic Step:** Checks external news for risks using RAG (Gemini + FAISS).
3.  **Human-in-the-Loop:** Pauses execution if a critical risk (e.g., Typhoon) is detected, waiting for human approval before proceeding.

## 🛠️ Tech Stack
* **Orchestration:** LangGraph (StateGraph, Checkpointers, Interrupts)
* **LLM:** Google Gemini 2.5 Flash
* **Vector DB:** FAISS (for RAG risk analysis)
* **Embeddings:** Google Generative AI Embeddings

## 🧩 Architecture
The graph consists of four nodes:
1.  `check_inventory`: Looks up product location/stock (Simulated ERP).
2.  `check_risks`: Vector search for news about the specific location.
3.  `human_risk_review`: **Interrupts** the workflow if "Typhoon" or "Closed" is detected.
4.  `synthesize_report`: Generates the final decision using Gemini.

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/ergaikwadketan/langgraph-supply-chain.git](https://github.com/ergaikwadketan/langgraph-supply-chain.git)
   cd langgraph-supply-chain
   ```
2. **Install dependencies:**

  ```bash
  pip install langgraph langchain-google-genai langchain-community faiss-cpu pandas
 ```
3. **Set your API Key:** Open the notebook and paste your Google API Key when prompted.

4. **Run the Notebook:** Execute the cells to see the agent pause when it detects the Typhoon in Taiwan.

## 🧠 Key Concepts Demonstrated
State Persistence: Using MemorySaver to maintain context.

Interrupts: Using interrupt to pause execution for human input.

Hybrid Intelligence: Mixing SQL-like logic (Pandas) with Vector Search.

---
**Created By Ketan Dilip Gaikwad**
