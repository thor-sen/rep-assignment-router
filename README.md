# Territory Routing Service

A FastAPI service that automatically assigns new HubSpot companies to sales reps based on geographic territory and company size. When a company is created in HubSpot, a webhook fires to this server, which looks up the company's state and employee count, applies deterministic routing rules, PATCHes the owner back to HubSpot, and logs the decision to an audit file.

## Tech Stack

- **Language:** Python
- **Framework:** FastAPI + Uvicorn
- **Libraries:** requests, python-dotenv, pydantic
- **API:** HubSpot CRM v3 (companies)
- **Infrastructure:** ngrok (webhook tunnel for local development)

## How It Fits Into the GTM System

This is the action layer. After leads are scored and prioritized by the upstream pipeline (enrichment, ML scoring, composite scoring), this router assigns them to the right rep so deals actually get worked. It reads from HubSpot and writes owner assignments back to HubSpot.

## Key Design Decisions

- **Idempotency via `seen_request_ids`** — HubSpot webhooks can fire multiple times for the same event. The router tracks processed object IDs in memory and short-circuits duplicates. This prevents a company from being re-routed or logged twice.
- **Deterministic routing over round-robin** — Territory assignment is based on fixed rules (region + company size), not load balancing. This means routing decisions are predictable, auditable, and don't depend on server state beyond the idempotency set.

**Webhooks over polling.** The router exposes a FastAPI endpoint that HubSpot POSTs to whenever a new company is created. The alternative is polling HubSpot on a schedule to check for new records. Polling wastes API calls and introduces latency between record creation and routing. Webhooks push events in real time and only fire when work actually needs doing. The tradeoff is webhook infrastructure complexity, but FastAPI makes this trivial.

**Enterprise cutoff at 10,000 employees.** The enterprise bucket is defined as companies with 10,000 or more employees. This threshold is a rule-of-thumb in B2B sales. Companies above this size have procurement complexity, multi-stakeholder decision processes, and deal sizes that warrant dedicated senior rep ownership. Below 10,000 employees, the motion looks more like standard mid-market selling and territory-based assignment works fine.

**State-to-region mapping reflects current team layout.** The routing rules map U.S. states to specific reps: Rourke owns the East Coast, Thorsen owns West and Central, Goose owns all enterprise regardless of region. This mapping is hardcoded to reflect the team composition at the time. A production system would make the mapping configurable through a database or config file, not Python code, so sales ops can update territories without a code change.

## Routing Matrix

| Condition | Assigned Owner |
|-----------|---------------|
| Enterprise (10,000+ employees), any region | Mikey Goose |
| East Coast, SMB/Mid-Market | Mike Rourke |
| West Coast, SMB/Mid-Market | Michael Thorsen |
| Central, SMB/Mid-Market | Michael Thorsen |
| State unknown or no rule match | Manual Assignment Queue |

## How to Run

**1. Install dependencies:**

```bash
pip install -r requirements.txt
```

**2. Install and start ngrok:**

```bash
brew install ngrok
ngrok http 8000
```

Copy the public URL (looks like `https://xxxx-xxxx.ngrok-free.app`).

**3. Create a `.env` file:**

```
HUBSPOT_API_KEY=pat-na1-your-token-here
OWNER_IDS=Rep Name:OWNER_ID_HERE,Rep Name:OWNER_ID_HERE
```

- `HUBSPOT_API_KEY` — Your HubSpot Private App token. Needs `crm.objects.companies.read` and `crm.objects.companies.write` scopes.
- `OWNER_IDS` — Comma-separated `Name:HubSpotOwnerID` pairs. Find owner IDs in HubSpot under Settings > Users & Teams.

**4. Configure HubSpot webhook:**

- Go to HubSpot > Settings > Integrations > Private Apps > your app > Webhooks
- Set target URL to `https://your-ngrok-url/route-company`
- Add subscription: `company.creation`
- Set status to Active

**5. Start the server:**

```bash
uvicorn server:app --reload
```

**6. Test it** — create a company in HubSpot with a state and employee count. The server should log the routing decision and update the owner.

## Endpoints

- **POST /route-company** — Receives HubSpot webhook payloads, applies routing logic, updates owner in HubSpot, logs decision to `audit_log.json`
- **GET /health** — Returns `{"status": "running"}`

## Documentation

For the full routing rules specification, see [routing_contract.md](routing_contract.md).

## Planned Extensions

- Persist `seen_request_ids` and audit log to a database so idempotency survives server restarts
- Add property change listeners so ownership updates when a company's state or employee count changes
- Replace ngrok with a stable deployment (cloud VM or serverless function) for a permanent webhook URL
- Add structured logging with log levels instead of writing directly to JSON
- Support weighted round-robin within territories for teams with multiple reps per region
# rep-assignment-router
