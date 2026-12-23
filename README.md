# BazaarSync: WhatsApp messages into structured records

A shopkeeper writes "Ramesh bought 2kg Sugar" on WhatsApp. BazaarSync sends the text to Claude, checks the answer, stores it as a transaction record and makes it available through a REST API.

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![API](https://img.shields.io/badge/API-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Twilio%20Sandbox-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQLite%20%7C%20PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

**Example:**
```
Input:  "Ramesh bought 2kg Sugar"
Output: {
  "customer_name": "Ramesh",
  "action": "bought",
  "item": "Sugar",
  "quantity": 2,
  "unit": "kg",
  "confidence": 0.97,
  "status": "parsed"
}
```

## It works with real WhatsApp messages

I ran it end to end twice: once by hand [through the API](docs/testing/manual-api-tests/), and once with messages sent from a real WhatsApp account, through Twilio's WhatsApp Sandbox and ngrok into the live server. The bot answered each message with "BazaarSync: recorded."

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/whatsapp-chat.png" alt="WhatsApp chat: Sita returned 1 packet biscuits, then Ramesh bought 2kg Sugar, each answered with BazaarSync: recorded"><br><b>In the chat.</b> The shopkeeper only types a normal message.</td>
<td width="50%" valign="top"><img src="docs/testing/real-whatsapp-flow/06-transactions-after-whatsapp-messages.png" alt="GET /transactions response with two records that came from WhatsApp: Ramesh bought 2 kg Sugar, and Sita returned 1 packet biscuits, both with status parsed"><br><b>In the database.</b> The same two messages, returned by <code>GET /transactions</code>. The sender's number is covered.</td>
</tr>
</table>

**The same two messages in the server logs**, from webhook to Claude to the database.

<img src="docs/testing/real-whatsapp-flow/08-server-logs-whatsapp-webhook.png" alt="JSON server logs for two WhatsApp messages: webhook hit, message received, Anthropic API call returning 200 OK, transaction stored with status parsed" width="850">

## What to open first

| Open | What you will see |
|---|---|
| [Test evidence](docs/testing/README.md) | Every test step with its screenshot and what it shows |
| [`app/llm_parser.py`](app/llm_parser.py) | The Claude prompt, the JSON validation and the fallback when the answer is bad |
| [`app/service.py`](app/service.py) | The one pipeline that both WhatsApp and the API use |

## How it works

```mermaid
flowchart TD
    A["Shopkeeper's WhatsApp<br/>'Ramesh bought 2kg Sugar'"] -->|inbound message| B["Twilio WhatsApp Sandbox<br/>(or Meta Cloud API in prod)"]
    B -->|"POST /webhook/whatsapp<br/>(From, Body)"| C["FastAPI: webhook.py"]
    C --> D["service.ingest_message()"]
    D --> E["llm_parser.py<br/>Claude (Anthropic API)"]
    E -->|"strict JSON contract"| F["schemas.ParsedPurchase<br/>(Pydantic validation)"]
    F --> G{"confidence &<br/>completeness check"}
    G -->|">= 0.6, has item"| H["status = parsed"]
    G -->|"partial match"| I["status = needs_review"]
    G -->|"no match / LLM error"| J["status = failed"]
    H --> K[("SQLite / Postgres<br/>transactions table")]
    I --> K
    J --> K
    D --> L["Structured JSON logs<br/>(request_id correlated)"]

    M["Any client (curl, Postman,<br/>internal dashboard)"] -->|"GET /transactions<br/>GET /transactions/{id}<br/>POST /parse<br/>GET /health"| N["FastAPI: api.py"]
    N --> K

    style E fill:#f5d0a9,stroke:#b5651d
    style K fill:#c9e4de,stroke:#2a6f4e
    style L fill:#eee,stroke:#999
```

1. Twilio forwards the WhatsApp message to `POST /webhook/whatsapp`.
2. Claude gets the raw text with a strict system prompt and must return one fixed JSON shape.
3. Pydantic validates that JSON. A malformed answer becomes a zero-confidence result, so the request does not crash.
4. The record is tagged `parsed`, `needs_review` or `failed`, and stored with the original message.
5. Each stage writes a JSON log line with a `request_id`, so one message can be followed from start to end.

The [architecture page](docs/architecture.md) explains each step, and the [pipeline diagram](docs/pipeline-diagram.md) shows the four stages in more detail.

## Quick start

You need Python 3.11+ and an [Anthropic API key](https://console.anthropic.com/).

```bash
git clone https://github.com/abdul4rehman215/Bazaarsync-Whatsapp-Workflow.git
cd Bazaarsync-Whatsapp-Workflow
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

```bash
cp .env.example .env
# then edit .env and set at minimum:
#   ANTHROPIC_API_KEY=sk-ant-...
```

```bash
uvicorn app.main:app --reload
```

Then try it without WhatsApp:

```bash
curl -X POST http://localhost:8000/parse \
  -H "Content-Type: application/json" \
  -d '{"message": "Ramesh bought 2kg Sugar"}'
```

```bash
curl http://localhost:8000/transactions
```

Swagger UI is at `http://localhost:8000/docs`. `pytest -v` runs the tests fully offline, because the LLM calls are mocked. `docker compose up --build` starts the app with Postgres.

To connect a real WhatsApp number, follow the [setup guide](docs/setup.md#connecting-a-real-whatsapp-number-twilio-sandbox). It also covers moving to Meta's WhatsApp Cloud API.

## API

| Method | Path | What it does |
|---|---|---|
| GET | `/health` | Liveness check |
| POST | `/parse` | Run the LLM pipeline on any raw text |
| GET | `/transactions` | List transactions, with filters and paging |
| GET | `/transactions/{id}` | Fetch a single transaction |
| POST | `/webhook/whatsapp` | Inbound WhatsApp webhook |

Authentication and filters are in the [API reference](docs/api-reference.md).

## Choices and trade-offs

- **Unclear messages are kept.** They are stored with the raw text and the confidence score, and tagged for a person to review.
- **One pipeline, two entry points.** WhatsApp and `/parse` call the same `ingest_message()`, so testing by hand tests the real path.
- **The model can be swapped.** `llm_parser.py` has an abstract parser class, and Claude is one implementation of it.
- **The database is one setting.** `DATABASE_URL` moves it from SQLite to Postgres.

Not done yet: Alembic migrations, retries around the Anthropic call, rate limiting, and a CSV export for shopkeepers. The full list is in [design decisions and trade-offs](docs/design-decisions.md).

## More detail

| Page | What is in it |
|---|---|
| [Setup](docs/setup.md) | Full install, Docker, Twilio Sandbox, Meta Cloud API and the project structure |
| [API reference](docs/api-reference.md) | Endpoints, authentication and filters |
| [Design decisions](docs/design-decisions.md) | The stack, why I chose it, and next steps |
| [Architecture](docs/architecture.md) | The flow, step by step |
| [Pipeline diagram](docs/pipeline-diagram.md) | The detailed four-stage diagram |
| [Testing](docs/testing/README.md) | API tests and the real WhatsApp run |

**Abdul Rehman** · [LinkedIn](https://linkedin.com/in/abdul4rehman215) · [More projects](https://github.com/abdul4rehman215)
