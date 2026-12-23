[Back to the front page](../README.md)

# API reference

| Method | Path                     | Auth | Description |
|--------|--------------------------|------|--------------|
| GET    | `/health`                | none | Liveness check |
| POST   | `/parse`                 | `X-API-Key` (optional) | Run the LLM pipeline on any raw text — no WhatsApp required |
| GET    | `/transactions`          | `X-API-Key` (optional) | List transactions; filter by `customer_name`, `item`, `status`; paginate with `limit`/`offset` |
| GET    | `/transactions/{id}`     | `X-API-Key` (optional) | Fetch a single transaction |
| POST   | `/webhook/whatsapp`      | Twilio signature (optional) | Inbound WhatsApp webhook |

Set `API_KEY` in `.env` to require the `X-API-Key` header on the data endpoints. Leave it blank for local development.

Full interactive reference: `/docs` (Swagger) or `/redoc`.

What the stored records look like: [testing screenshots](testing/README.md).
