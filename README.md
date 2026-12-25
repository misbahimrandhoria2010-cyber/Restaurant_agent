# Restaurant_agent
# Saffron Courtyard — AI Restaurant Assistant

An autonomous, persistent AI restaurant assistant and admin console for **Saffron Courtyard** (Block 4, Clifton, Karachi), built with **FastAPI**, **Pydantic AI**, and a **React-in-HTML glassmorphism + sticker UI**.

## Key Features

* **Multilingual Support:** Responds naturally in **English**, **Urdu (`اردو`)**, and **Roman Urdu**.
* **Grounded Knowledge Base Q&A:** Answers menu, pricing, opening hours, and delivery area questions strictly from the restaurant PDF knowledge base (`pypdf`).
* **Delivery Orders Lifecycle:** Validates item codes/quantities, enforces the **Rs 800 minimum before delivery fee** (Clifton, DHA, Saddar, PECHS), generates `ORD-...` IDs, checks status, and supports order modification or cancellation prior to dispatch (`Out for Delivery` / `Delivered`).
* **Table Reservations (90-Minute Slots):** Assigns the smallest free non-overlapping table (`RES-...`) for 90-minute windows across a 30-day booking window, checks overlapping slots, and supports booking modification or cancellation.
* **Complaints & Guardrails:** Logs complaints (`CMP-...`) only against valid existing Order IDs without promising refunds or discounts, and politely declines off-topic requests.
* **Email Confirmations:** Sends real confirmation/update/cancellation emails via SMTP when `SMTP_USER` and `SMTP_PASS` are configured, and records every message in an in-memory/persisted outbox (`outbox-simulated` fallback) when SMTP is not set.
* **Multi-Session Chat History & Persistence:** Persists orders, reservations, complaints, emails, and multi-session chat threads (`+ New Chat` and clickable sidebar history) to `saffron_state.json`.
* **Internal Admin Dashboard:** Switch between **Chat** and **Admin** views in the UI to inspect orders, reservations, complaints, and emails, and update order statuses (`Confirmed`, `Preparing`, `Out for Delivery`, `Delivered`, `Cancelled`).
* **Multi-Model Fallback:** Automatically cycles through configured Gemini models in `MODEL_CHAIN` if a model encounters temporary errors or high demand.

## Tech Stack

* **Backend:** FastAPI, Uvicorn, Pydantic
* **AI Agent:** Pydantic AI + Google Gemini models (`MODEL_CHAIN` fallback)
* **PDF Parsing:** `pypdf`
* **Frontend:** React 18 & Babel standalone served via HTML with glassmorphism + sticker styling
* **Persistence & Tunneling:** JSON state snapshot (`saffron_state.json`) + `cloudflared` / `uvicorn` for Colab or cloud hosting

## Project Structure

```text
.
├── agent.py          # Pydantic AI agent, restaurant tools, overlap/pricing logic, SMTP/outbox & state helpers
├── server.py         # FastAPI routes, session endpoints, admin endpoints, and React UI template
├── stickers.json     # Optional sticker image mapping for the UI
└── *.pdf             # Restaurant knowledge base PDF
