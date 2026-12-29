# ShopEasy — AI Shopping Assistant

An Agentic AI shopping assistant built with **CrewAI, RAG (Retrieval-Augmented Generation), and MCP (Model Context Protocol)**. The assistant answers product questions only from the store catalogue and manages a shopping cart through MCP tools — it never invents products or prices.

## Features

- Answers product, price, feature, delivery and returns questions from a product catalogue PDF using RAG
- Product-level chunking with `all-MiniLM-L6-v2` embeddings stored in ChromaDB (top-3 retrieval)
- CrewAI agent (Gemini LLM) grounded by instruction: always search the catalogue first
- FastMCP server with 5 tools: `search_products`, `add_to_cart`, `remove_from_cart`, `view_cart`, `clear_cart`
- Cart persisted in Excel (`cart.xlsx`) using Pandas
- Streamlit chat UI with live cart sidebar
- FastAPI backend with `/ask` and `/cart` endpoints

## Tech Stack

Python · CrewAI · Gemini · ChromaDB · Sentence Transformers · FastMCP · Streamlit · FastAPI · Pandas · PyPDF

## Project Structure

```
agent.py              # CrewAI agent + MCP adapter
mcp_server.py         # FastMCP server with shopping tools
rag.py                # PDF loading, chunking, embeddings, ChromaDB
app.py                # Streamlit chat UI
api.py                # FastAPI backend
products_catalog.pdf  # Product catalogue (12 products)
requirements.txt
```

## How to Run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Create a `.env` file with your API key:

```
GOOGLE_API_KEY=your_api_key_here
```

3. Run the Streamlit app:

```bash
streamlit run app.py
```

Or run the API:

```bash
uvicorn api:app --reload
```

## Example Questions

- Which headphones do you have and what is the price?
- Add 2 power banks to my cart
- Show my cart
- Remove the laptop stand from my cart

## Author

**C Praveen Teja** — BCA in Data Science, SRM University, Chennai
LinkedIn: https://www.linkedin.com/in/praveen-teja-c-b469a1199
