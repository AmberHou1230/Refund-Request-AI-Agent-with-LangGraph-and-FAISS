# Refund Request AI Agent with LangGraph and FAISS

## Business Objective

Refund decisions can depend on a customer's tier, the product category, delivery date, and return reason. Handling these checks manually can lead to inconsistent decisions. This project explores a workflow that verifies orders, retrieves applicable written policies, records decisions, and drafts customer notifications.

## Goal

Use a LangGraph supervisor to coordinate three agents. The Validation Agent checks customer and order records, the Policy Agent retrieves relevant rules from FAISS, and the Communication Agent prepares a notification and records the outcome.

## Tech Stack

| Component | Technology |
| --- | --- |
| Application | Python 3.12, Streamlit |
| Orchestration | LangGraph, LangChain |
| Model and retrieval | OpenAI chat and embedding models, FAISS |
| Persistence | SQLAlchemy, SQLite |
| Optional delivery | Gmail API with OAuth 2.0 |

## Approach

1. **Set up the environment and dependencies.** Create a Python environment and configure OpenAI. Gmail OAuth is optional for the demo.
2. **Prepare the relational database.** Model customers, products, orders, and processed refund requests in SQLAlchemy. Load the included synthetic records into SQLite.
3. **Orchestrate the agents.** Use a LangGraph supervisor to delegate validation, policy, and communication tasks to agents with distinct tools.
4. **Integrate database tools.** Look up customers, verify orders, fetch products, and persist outcomes and communication records.
5. **Retrieve relevant policies.** Embed the Markdown SOPs in FAISS and retrieve passages covering return windows, eligibility, refund calculations, tier benefits, and exceptions.
6. **Prepare customer communications.** Generate a notification describing the decision. The demo previews the notification by default. Gmail sending requires explicit opt-in and local OAuth credentials.
7. **Build the Streamlit interface.** Use chat session state to retain conversation context and display agent activity.
8. **Validate the workflow.** Exercise eligible, expired, and missing-order cases and inspect the policy excerpts, decision, and notification preview.

## Architecture

```mermaid
flowchart TD
    UI[Streamlit chat] --> S[LangGraph supervisor]
    S --> V[Validation agent]
    S --> P[Policy agent]
    S --> C[Communication agent]
    V --> D[SQLite order records]
    P --> F[FAISS policy index]
    C --> R[Request log and email preview]
```

## Project Files

| File | What it does |
| --- | --- |
| [chatbot_app.py](chatbot_app.py) | Streamlit chat interface and session state |
| [database_creation.py](database_creation.py) | SQLite schema and CSV data import |
| [src/agents.py](src/agents.py) | Supervisor and specialist workflows |
| [src/db_tools.py](src/db_tools.py) | Customer, order, product, and refund record tools |
| [src/vector_db_creation.py](src/vector_db_creation.py) | Builds a FAISS index from the SOP documents |
| [src/vector_db_tools.py](src/vector_db_tools.py) | Searches and retrieves policy passages |
| [src/email_tools.py](src/email_tools.py) | Notification previews, optional Gmail delivery, and communication logs |
| [src/model.py](src/model.py) | OpenAI model configuration |
| [sop_documents/](sop_documents/) | Example policies for tiers, eligibility, products, calculations, and exceptions |
| [data/](data/) | Synthetic demo customer, product, and order |

## Run Locally

Use Python 3.12. Add your OpenAI key to a local copy of the example configuration before building the index.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp src/config.example.yaml src/config.yaml
# Set your OpenAI API key in src/config.yaml.
python database_creation.py
python -m src.vector_db_creation
streamlit run chatbot_app.py
```

Ask about order `ORD001` for `demo@example.invalid`. Adjust the synthetic dates when testing specific return windows. Build the FAISS index locally from the bundled SOPs and only use that trusted local index. OpenAI requests may incur usage charges.

Source: supplied **Build a Refund Request AI Agent using LangGraph and FAISS** solution materials.
