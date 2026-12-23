[Back to the front page](../README.md)

# Stack, design decisions and trade-offs

## Stack

| Layer          | Choice                                   | Why |
|----------------|-------------------------------------------|-----|
| API framework  | FastAPI                                   | async, auto OpenAPI docs, Pydantic-native |
| LLM            | Claude (Anthropic API)                    | strict JSON-mode-style prompting, reliable structured extraction |
| Database       | SQLite (dev) / PostgreSQL (prod)          | SQLAlchemy makes this a one-line swap |
| WhatsApp inbound | Twilio WhatsApp Sandbox                 | fastest path to a real WhatsApp number for demo/trial; Meta Cloud API noted in [setup](setup.md#connecting-a-real-whatsapp-number-twilio-sandbox) for production |
| Logging        | Structured JSON via stdlib `logging`      | drop-in for CloudWatch/Datadog/ELK, no extra infra |
| Tests          | pytest + pytest-mock                      | LLM calls are mocked so tests run offline and fast |

## Design decisions worth knowing

- **Confidence-based triage, not silent failure.** Every message is stored, tagged `parsed`, `needs_review`, or `failed`, along with the raw text and the LLM's own confidence score. Nothing that arrives is ever dropped — ambiguous messages surface for human review instead of corrupting the data or crashing the request.
- **One ingestion pipeline, two entry points.** `service.ingest_message()` is called by both the WhatsApp webhook and the `/parse` endpoint, so you can fully test and demo the system without a live WhatsApp connection, and the two paths can never drift apart in behavior.
- **Provider-swappable LLM layer.** `llm_parser.py` defines an abstract `BaseLLMParser`; `AnthropicParser` is the concrete implementation. Adding another model later is a new subclass, not a rewrite.
- **DB-agnostic by design.** SQLAlchemy + a single `DATABASE_URL` env var means moving from SQLite (dev) to Postgres (prod) requires zero code changes.
- **Structured logs from day one.** Every log line is JSON with a `request_id`, so a single inbound message can be traced through parsing, validation, and storage in any log aggregator.

## Known trade-offs / next steps for a longer engagement
- Add Alembic migrations instead of `create_all` once the schema needs to evolve safely in production.
- Add a retry/backoff wrapper around the Anthropic call for transient network errors.
- Add rate limiting on `/webhook/whatsapp` and `/parse`.
- Add a `/transactions/export` (CSV) endpoint for shopkeeper-facing reporting.
