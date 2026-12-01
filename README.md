# TrustPrint — Device Fingerprinting Based Access Control System

**TrustPrint** is a Zero Trust device access control system that identifies endpoints using **Operating System & Version**, **Open TCP Ports**, and **MAC Address OUI Vendor**, hashes them with **SHA-256**, and computes a weighted trust score (`ALLOW`, `CHALLENGE`, or `DENY`) with environmental risk penalties.

---

## Full-Stack Architecture

- **Frontend / App Shell:** Next.js 15 App Router (React 19, TypeScript, Tailwind CSS v4, Chart.js, Lucide Icons)
- **Backend API Routes (Node.js Runtime):**
  - `GET /api/health` — SQLite database health and table counts
  - `GET, POST /api/devices` & `GET, PATCH, DELETE /api/devices/[id]` — Device enrollment, deduplication, status toggles, passkey metadata, deletion
  - `POST /api/access/verify` — Authoritative server-side scoring engine & audit logging
  - `GET, POST, DELETE /api/logs` — Access log queries, step-up verification logging, and log clearing
  - `GET, PUT, POST /api/settings` — Policy weights, thresholds, default ports, and demo/clear resets
  - `GET, POST /api/agent` — Python `agent.py` telemetry ingestion and snapshot persistence
  - `GET /api/analytics` — SQL-aggregated dashboard analytics with seeded vs. live provenance
- **Database:** Built-in Node.js SQLite (`node:sqlite`, `DatabaseSync`) persisted at `data/trustprint.db` (excluded from Git via `.gitignore`)
- **Hardware Collector:** Python 3 (`agent/agent.py`) using standard libraries (`platform`, `uuid`, `socket`, `hashlib`, `json`, `argparse`)

---

## Project Structure

```text
TrustPrint/
├── app/
│   ├── api/
│   │   ├── access/verify/route.ts
│   │   ├── agent/route.ts
│   │   ├── analytics/route.ts
│   │   ├── devices/route.ts
│   │   ├── devices/[id]/route.ts
│   │   ├── health/route.ts
│   │   ├── logs/route.ts
│   │   └── settings/route.ts
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── TrustPrintApp.tsx        # Backend-connected shell + error boundary
│   ├── ui/                      # Shared enterprise UI components
│   └── modules/                 # Dedicated UI components for all 13 modules
├── data/
│   └── trustprint.db            # Auto-initialized SQLite database (gitignored)
├── lib/
│   ├── server/
│   │   ├── db.ts                # SQLite schema, indexes, parameterized queries
│   │   ├── validation.ts        # Payload size limits & input sanitization
│   │   └── accessService.ts     # Server-side verification & challenge OTP service
│   └── trustprint/
│       ├── api.ts               # Typed frontend API client
│       ├── fingerprint.js       # OUI database, MAC validator, SHA-256 engine
│       ├── scoring.js           # Weighted scoring, Jaccard ports, risk penalties
│       ├── simulator.js         # Attack simulation helpers
│       ├── security.js          # Threat intel demo, compliance, WebAuthn helpers
│       ├── storage.js           # CSV/NDJSON exports + demo seed definitions
│       └── types.ts
├── agent/
│   ├── agent.py                 # Python 3 device collector
│   └── requirements.txt
└── tests/
    ├── test_scoring.js          # Scoring engine & Test Cases A–G verification
    ├── test_backend_api.mjs     # SQLite persistence & full-stack API integration suite
    └── test_agent.py            # Python collector unit tests
```

---

## Windows PowerShell Setup, Execution & Testing

Requires **Node.js 22+** (built-in `node:sqlite`) and **Python 3.9+**.

```powershell
# 1. Install dependencies
npm install

# 2. Verify production build & lint
npm run build
npm run lint

# 3. Start the Next.js server (Terminal 1)
npm run dev
```

Open `http://localhost:3000` in Chrome. The SQLite database `data\trustprint.db` is created and initialized automatically on first API request.

In a second PowerShell terminal:

```powershell
# 4. Run Python collector and push live hardware snapshot to SQLite backend
python agent\agent.py --post http://localhost:3000/api/agent

# 5. Run all automated test suites (with dev server running on port 3000)
node tests\test_scoring.js
node tests\test_backend_api.mjs
python -m unittest tests\test_agent.py -v
```

---

## Security & Academic Demonstration Scope

- **Parameterized SQL & Input Validation:** Every SQLite query uses prepared `?` parameters, strict JSON size limits (`64 KB`), and server-side score calculation (client-supplied scores or decisions are ignored).
- **WebAuthn Passkeys:** Only public credential metadata (`credentialId`, algorithm, `rpId`, timestamps) is persisted in SQLite; private keys never leave the authenticator. Cryptographic assertion verification uses browser WebAuthn APIs rather than a full production FIDO2 attestation server.
- **Academic Scope:** Designed as a local Zero Trust engineering demonstration rather than a production enterprise identity provider.
