[Back to the front page](../README.md)

# Setup

## 1. Prerequisites
- Python 3.11+
- An [Anthropic API key](https://console.anthropic.com/)
- (Optional, for real WhatsApp messages) A [Twilio](https://www.twilio.com/) account with the WhatsApp Sandbox enabled

## 2. Clone & install
```bash
git clone https://github.com/abdul4rehman215/Bazaarsync-Whatsapp-Workflow.git
cd Bazaarsync-Whatsapp-Workflow
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

## 3. Configure environment
```bash
cp .env.example .env
# then edit .env and set at minimum:
#   ANTHROPIC_API_KEY=sk-ant-...
```

## 4. Run locally
```bash
uvicorn app.main:app --reload
```
The API is now live at `http://localhost:8000`. Interactive docs (Swagger UI): `http://localhost:8000/docs`.

## 5. Try it without WhatsApp (fastest way to verify everything works)
```bash
curl -X POST http://localhost:8000/parse \
  -H "Content-Type: application/json" \
  -d '{"message": "Ramesh bought 2kg Sugar"}'
```

Then list what was stored:
```bash
curl http://localhost:8000/transactions
```

## 6. Run tests
```bash
pytest -v
```
All LLM calls are mocked in tests, so this runs fully offline.

## 7. Run with Docker (app + Postgres)
```bash
docker compose up --build
```

## Connecting a real WhatsApp number (Twilio Sandbox)

1. In the Twilio Console, activate the **WhatsApp Sandbox** (Messaging → Try it out → Send a WhatsApp message).
2. Join the sandbox from your phone by sending the given code to the sandbox number.
3. Expose your local server publicly for the webhook (e.g. `ngrok http 8000`).
4. In the Sandbox settings, set **"When a message comes in"** to:
   ```
   https://<your-ngrok-domain>/webhook/whatsapp
   ```
5. Send `"Ramesh bought 2kg Sugar"` to the sandbox number from WhatsApp — it will appear via `GET /transactions` within seconds.
6. For production, set `TWILIO_VALIDATE_SIGNATURE=true` in `.env` so only genuine Twilio requests are accepted.

**Moving to Meta's WhatsApp Cloud API for production:** Meta sends JSON (not form-encoded) payloads with a different shape and requires webhook verification (a `GET` challenge-response handshake). Only `app/webhook.py` needs to change — swap the `Form(...)` parameters for a JSON body parser matching Meta's payload, and add the verification `GET` route. `service.ingest_message()` and everything downstream is unchanged.

## Project structure

```
bazaarsync-whatsapp-workflow/
├── app/
│   ├── main.py             # FastAPI app, middleware, startup
│   ├── config.py           # env-driven settings
│   ├── logger.py           # structured JSON logging
│   ├── database.py         # SQLAlchemy engine/session
│   ├── models.py           # Transaction ORM model
│   ├── schemas.py          # Pydantic request/response/LLM-output schemas
│   ├── llm_parser.py       # Claude prompt + JSON validation + fallback
│   ├── service.py          # shared ingest pipeline (webhook + /parse both use this)
│   ├── webhook.py          # POST /webhook/whatsapp (Twilio)
│   └── api.py              # /parse, /transactions, /health
├── tests/                  # pytest suite (offline, LLM mocked)
├── docs/architecture.md    # architecture diagram + explanation
├── requirements.txt
├── Dockerfile
├── docker-compose.yml      # app + Postgres
└── .env.example
```
