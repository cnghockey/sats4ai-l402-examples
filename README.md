# sats4ai-l402-examples

**Code examples for integrating with Sats4AI's L402 API — 33+ pay-per-use AI tools with Bitcoin Lightning.**

No signup. No API keys. No KYC. Just HTTP requests + Lightning payments.

## What is L402?

L402 lets you pay for API access with Bitcoin instead of signing up for accounts. The flow:

1. **Send a request** → server returns `402 Payment Required` with a Lightning invoice
2. **Pay the invoice** → your wallet gives you a `preimage` (proof of payment)
3. **Resend with proof** → `Authorization: L402 <macaroon>:<preimage>`

That's it. Works with any HTTP client and any Lightning wallet.

## Quick Start

### curl (simplest)

```bash
# Step 1: Request → get 402 + invoice
curl -s -D - -o /dev/null -X POST https://sats4ai.com/api/l402/generate-image \
  -H "Content-Type: application/json" \
  -d '{"input": {"prompt": "a cat in space"}}' 2>&1 | grep -i www-authenticate

# Step 2: Pay the invoice with any Lightning wallet

# Step 3: Resend with proof
curl -X POST https://sats4ai.com/api/l402/generate-image \
  -H "Content-Type: application/json" \
  -H "Authorization: L402 <macaroon>:<preimage>" \
  -d '{"input": {"prompt": "a cat in space"}}'
```

See [examples/curl/](examples/curl/) for complete scripts.

### lnget (auto-pays)

[lnget](https://github.com/lightninglabs/lnget) is Lightning Labs' L402 client: it sees the 402, pays the invoice from your node, retries with the proof, and caches the token — one command instead of three.

```bash
go install github.com/lightninglabs/lnget/cmd/lnget@latest

lnget -X POST https://sats4ai.com/api/l402/generate-image \
  -H "Content-Type: application/json" \
  -d '{"input": {"prompt": "a cat in space"}}'
```

**Spend cap.** lnget refuses any invoice above its default per-request cap on *your* side, after the 402 and before paying — the server never sees it, so a dearer service silently fails to run. For those, pass `--max-cost <sats>` (or `lnget config set l402.max_cost_sats <sats>`). The current cap, the services priced above it, and the metered services that can exceed it are published live, so you can budget before the first call:

```bash
curl -s https://sats4ai.com/.well-known/l402 | jq .authentication.client_spend_cap
```

Sats4AI tokens are bound to one service and one quantity and expire in 10 minutes; when lnget's per-domain cached token is rejected, it pays the fresh invoice on its own — one extra round-trip, never a failure.

### Python

```bash
pip install requests
```

```python
from lib.l402_client import L402Client

client = L402Client()

# Get invoice
invoice_data = client.request("generate-image", {"input": {"prompt": "a cat in space"}})
print(f"Pay this invoice: {invoice_data['invoice']}")

# After paying, submit proof
preimage = input("Enter preimage from wallet: ")
result = client.complete(invoice_data, preimage)
```

See [examples/python/](examples/python/) for all services.

### Node.js

```javascript
// Node.js 18+ (built-in fetch, no dependencies needed)
import { requestL402, completeL402 } from "./lib/l402-client.mjs";

// Get invoice
const challenge = await requestL402("generate-image", {
  input: { prompt: "a cat in space" },
});
console.log(`Pay this invoice: ${challenge.invoice}`);

// After paying, submit proof
const preimage = "your_preimage_here";
const result = await completeL402(challenge, { input: { prompt: "a cat in space" } }, preimage);
```

See [examples/node/](examples/node/) for all services.

## Available Services

### AI Generation
| Endpoint | Description | Price |
|----------|-------------|-------|
| `generate-image` | Image from text prompt | 100-1,200 sats (by model) |
| `generate-text` | AI chat / text completion (text only) | ~15-680 chars/sat (by tier) |
| `generate-video` | Video from text (async) | 250-400 sats/sec (720p 250 / 1080p 400) |
| `animate-image` | Video from image (async) | 250-400 sats/sec (720p 250 / 1080p 400) |
| `generate-music` | Music with AI vocals, or an instrumental (structure tags, no words) | 300 sats a song, any length |
| `generate-3d-model` | Photo to 3D GLB (async) | 1,600 sats |
| `translate-text` | Translate (167 languages) | ~680 chars/sat on the standard engine, min 1 sat |
| `translate-epub` | Translate a whole EPUB into another language — EPUB in, EPUB out, markup intact (async) | per character on the target language's engine rate, min 50 sats |

> **Translation price varies by language.** The target language picks the engine, so a language
> served by a stronger model costs more than the standard engine. `GET /api/languages`
> returns the exact price, the model and its measured chrF score for every language, and the 402
> challenge always quotes the real amount before you pay.


### Audio & Speech
| Endpoint | Description | Price |
|----------|-------------|-------|
| `text-to-speech` | Text to audio (602+ languages, 3 tiers) | OmniVoice ~60 chars/sat, Inworld ~12 chars/sat, Minimax ~3 chars/sat |
| `transcribe-audio` | Audio to text (async) | 10 sats/min |
| `clone-voice` | Clone voice from audio | 7,500 sats |
| `epub-audiobook` | Book to audiobook (async) | 500+ sats |

### Image Processing
| Endpoint | Description | Price |
|----------|-------------|-------|
| `remove-background` | Remove background, transparent PNG (BiRefNet) | 18 / 47 / 90 sats by photo size (up to 4.2 / 12.6 / 25 MP) |
| `upscale-image` | Upscale 2x/4x with Kandinsky Image SR 2.0 | 60 sats |
| `restore-face` | Restore blurry/damaged faces (CodeFormer) | 25 sats |
| `colorize-image` | Colorize B&W photos (DDColor) | 5 sats |
| `detect-nsfw` | Classify image safety | 2 sats |
| `detect-objects` | Detect objects with bounding boxes | 5 sats |
| `render-card` | Typographic title card (PNG/JPEG), deterministic layout | 5 sats |
| `remove-object` | Remove objects by description — no mask | 130 sats |
| `edit-image` | AI image editing | 200 sats |

### Vision & Documents
| Endpoint | Description | Price |
|----------|-------------|-------|
| `analyze-image` | Describe image content | 21 sats |
| `extract-document` | OCR (PDF/image to text) | 4 sats/page |
| `extract-receipt` | Receipt to structured JSON | 4 sats/page |
| `convert-file` | Convert between 200+ formats | 100 sats |
| `merge-pdfs` | Merge PDFs into one | 100 sats |
| `convert-html-to-pdf` | HTML/Markdown to PDF | 50 sats |

### Communication
| Endpoint | Description | Price |
|----------|-------------|-------|
| `send-email` | Send email to any address | 200 sats |
| `send-sms` | SMS worldwide | varies |
| `place-call` | Automated phone call | varies |
| `ai-call` | AI voice agent call (async) | per minute, varies by destination |
| `shurikenobi-setup` | [ShurikenObi](https://sats4ai.com/shurikenobi), a duress alert for people who hold bitcoin. Set it up once. Later, one web request makes us call and text the contacts you chose. Not an emergency service | prepaid per alert, varies by the country of each contact |

**Free endpoints** (no payment required):
- `GET /api/l402/models` — list all models and pricing
- `GET /api/l402/job-status?requestId=...&jobType=...` — poll async jobs
- `POST /api/shurikenobi/quote` — price of a ShurikenObi setup ([guide](https://sats4ai.com/shurikenobi/setup.md))

## Service Discovery

Machine-readable manifests for agents:

```bash
# OpenAPI 3.1 spec — generate typed clients, validate payloads, import
# into Postman/Insomnia. L402 + MPP security schemes, error-code enum
# on 4XX responses. Auto-synced from the L402 catalog.
GET https://sats4ai.com/api/openapi.json

# Full service catalog — each service now embeds `input_schema`
# (JSON Schema Draft 2020-12) and `failure_codes` (mapped error codes).
GET https://sats4ai.com/.well-known/l402-services

# Plain-text LLM usage guide (llms.txt convention)
GET https://sats4ai.com/llms.txt

# Error code catalog
GET https://sats4ai.com/api/error-codes

# MCP tool catalog with latency (p50/p95), reliability, and failure modes
GET https://sats4ai.com/api/mcp/discovery

# Semantic search — find tools by capability
GET https://sats4ai.com/api/discover?q=translate

# Per-service metadata with enums and input schemas
GET https://sats4ai.com/api/l402/{service}
```

Every paid service includes **performance metadata** (latency p50/p95, reliability rating, known failure modes, mapped error codes) so agents can make informed routing decisions.

### Generate a typed client from OpenAPI

```bash
# TypeScript
npx @hey-api/openapi-ts -i https://sats4ai.com/api/openapi.json -o ./sats4ai

# Python
openapi-python-client generate --url https://sats4ai.com/api/openapi.json

# Go
oapi-codegen -package sats4ai https://sats4ai.com/api/openapi.json > sats4ai/client.go
```

The spec declares `L402` and `MPP` as HTTP security schemes, documents the 402 response + `WWW-Authenticate` shape, and enumerates every possible `error_code` on 4XX responses so your client gets typed error branches out of the box.

## Async Services

Video, 3D, transcription, AI calls, and audiobook endpoints return `202 Accepted` with a `poll_url`:

```json
{
  "status": 202,
  "body": {
    "requestId": "pred_abc123",
    "status": "processing",
    "poll_url": "/api/l402/job-status?requestId=pred_abc123&jobType=video",
    "poll_interval_ms": 5000
  }
}
```

Poll until `status` is `COMPLETED`, then read `result`.

## Error Handling & Refunds

All services use **prepaid billing** with instant invoice settlement. If a service fails after payment:

- The error response includes an `error_code` field identifying the failure type
- The error response includes a `refund` object with an `lnurl_withdraw` field
- Claim the refund with any Lightning wallet that supports LNURL-withdraw
- First 2 failures per 15-minute window: full refund. After that: 2 sat routing fee deducted.

**Example error response:**
```json
{
  "error": "Image generation timed out",
  "error_code": "TIMEOUT",
  "refund": {
    "charge_id": 12345,
    "refund_amount": 200,
    "lnurl_withdraw": "lnurl1dp68gurn8ghj7...",
    "status": "pending"
  }
}
```

### Error Codes

| Code | Meaning | Action |
|------|---------|--------|
| `TIMEOUT` | Service timed out | Retry later or try different model |
| `CONTENT_FILTERED` | Safety filter triggered | Rephrase prompt |
| `RATE_LIMITED` | Too many requests | Wait and retry |
| `INVALID_INPUT` | Bad parameters | Fix request parameters |
| `SERVICE_ERROR` | Service failure | Try different model |
| `L402_INVALID_PARAMS` | Pre-payment validation failed | Fix and resubmit — no invoice created |
| `L402_UPSTREAM_FAILED` | Upstream failed after payment | Refund issued via LNURL-withdraw |
| `L402_REFUND_ISSUED` | Response has a `refund` object | Claim LNURL-withdraw |
| `L402_DEDUP_HIT` | Request served from dedup cache | No new payment required |
| `L402_AUTO_ROUTED` | Routed via `model: 'auto'` | Chosen model in `X-Route-Model` header |
| `L402_ESTIMATE_ONLY` | Price estimate from `/api/estimate-cost` | No invoice created |
| `L402_CALLBACK_INVALID` | `callback_url` rejected | Must be public HTTPS |

Full catalog: [`/api/error-codes`](https://sats4ai.com/api/error-codes). The `X-Error-Code` response header carries the same value as the body `error_code` — agents should branch on `error_code`, not the free-text message.

### Refund Object Fields

| Field | Type | Description |
|-------|------|-------------|
| `charge_id` | number | ID of the original charge |
| `refund_amount` | number | Amount in sats being refunded |
| `lnurl_withdraw` | string | Bech32-encoded LNURL-withdraw link |
| `status` | string | Refund status (`pending`, `claimed`, `expired`) |

**Claiming the refund:**
- **CLI**: Paste the `lnurl_withdraw` value into any LNURL-compatible wallet
- **Programmatic**: Decode the bech32 LNURL to get the callback URL, then follow the [LNURL-withdraw spec](https://github.com/lnurl/luds/blob/luds/03.md)

## Authentication Format

**L402 scheme** (recommended):
```
Authorization: L402 <base64_macaroon>:<hex_preimage>
```

**MPP/Payment scheme** (IETF draft):
```
Authorization: Payment <base64url_json>
```
Where the JSON is `{"challenge": {"id": "<chargeId>", "macaroon": "<base64>"}, "payload": {"preimage": "<hex>"}}`

Both are returned in the `www-authenticate` header. Use whichever your client supports.

**Token expiry:** L402 tokens are valid for **10 minutes** after the 402 response. Pay the invoice and submit your authorized request within that window.

## Pair with MCP

If you're using an MCP-compatible AI (Claude, Cursor, etc.), you don't need this repo. Just use the MCP server:

```json
{
  "mcpServers": {
    "sats4ai": {
      "url": "https://sats4ai.com/api/mcp"
    }
  }
}
```

See the [MCP repo](https://github.com/cnghockey/sats4ai-mcp-server) for setup instructions.

## Links

- **Website**: [sats4ai.com](https://sats4ai.com)
- **L402 Docs**: [sats4ai.com/l402](https://sats4ai.com/l402)
- **OpenAPI 3.1 Spec**: [sats4ai.com/api/openapi.json](https://sats4ai.com/api/openapi.json)
- **llms.txt**: [sats4ai.com/llms.txt](https://sats4ai.com/llms.txt)
- **MCP Server**: [github.com/cnghockey/sats4ai-mcp-server](https://github.com/cnghockey/sats4ai-mcp-server)
- **Service Discovery**: [sats4ai.com/.well-known/l402-services](https://sats4ai.com/.well-known/l402-services)
- **Semantic Search**: [sats4ai.com/api/discover](https://sats4ai.com/api/discover)
- **ShurikenObi triggers** (buttons, sensors, a decoy wallet): [github.com/cnghockey/shurikenobi-triggers](https://github.com/cnghockey/shurikenobi-triggers)
- **More from us**: [Wandless VR Video Player](https://github.com/cnghockey/wandless-vr-video-player) · [VLC for Android subtitle fix](https://github.com/cnghockey/vlc-android-subtitle-url-fix) · [Bestway Spa Relay](https://github.com/cnghockey/bestway-spa-relay) · [EvoStart Car Relay](https://github.com/cnghockey/evo-start-relay)

## Support / donate
HTTP 402 "Payment Required" sat unused for decades. We are happy to give it a job.

If this was useful to you and you like what we do, consider sending a few sats our way:

⚡ **`sats4ai@blink.sv`**

(It's a **Bitcoin Lightning** address: pay it from any Lightning wallet. Looks like an email, isn't one. Lightning sats only: no on-chain, no fiat, no cards, no altcoins, no refunds on gratitude.)

Not this time? That's cool too. We've been there. A star on the repo is a free hug.

## License

MIT
