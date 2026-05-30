# AIShield Gateway

> AI-Powered API Security & Abuse Detection Platform

An intelligent API gateway that uses machine learning to detect, classify, and mitigate API abuse in real-time. Unlike traditional rate limiters that use fixed thresholds, AIShield learns each client's behavioral baseline and flags deviations — making it effective against sophisticated attacks while never blocking legitimate automation.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Data Flow](#data-flow)
- [Intelligent Rate Limiter](#intelligent-rate-limiter)
- [AI/ML Models](#aiml-models)
- [Tech Stack](#tech-stack)
- [Phase-Wise Development](#phase-wise-development)
- [Getting Started](#getting-started)
- [API Reference](#api-reference)

---

## Features

### Core Security

| Feature | Description |
|---------|-------------|
| Adaptive Rate Limiting | Per-user limits that adjust based on ML risk scoring, not fixed thresholds |
| Anomaly Detection | Statistical baseline modeling per API consumer with seasonal awareness |
| Bot vs Human Classification | Behavioral fingerprinting using request timing, headers, and navigation flow |
| Credential Abuse Detection | Brute force, credential stuffing, and token hijacking pattern recognition |
| Content Threat Detection | SQL injection, XSS, and prompt injection detection via ML classifiers |
| Geo & Network Intelligence | IP reputation, impossible travel, TOR/VPN detection, ASN risk scoring |

### AI/ML Engineering

| Feature | Description |
|---------|-------------|
| Real-Time ML Inference | Feature extraction + model ensemble scoring in < 10ms per request |
| Online Learning | Models adapt to new patterns without redeployment |
| LLM Threat Analysis | Natural language summaries, incident reports, and chat-based querying |
| Embeddings Clustering | Vector similarity search to detect novel attack patterns |
| Automated Policy Generation | AI suggests security rules; human-in-the-loop approval |
| Explainable AI (XAI) | Every block includes SHAP-based explanation of why it was flagged |
| Model Drift Detection | Monitors production vs training distribution divergence |

### Platform

| Feature | Description |
|---------|-------------|
| Real-Time Dashboard | Live traffic, threat map, model health, alert feed |
| Multi-Tenant Support | Per-tenant policies, dashboards, and isolation |
| Incident Management | Timeline, AI summaries, escalation workflows |
| Alerting | Slack, PagerDuty, email, webhook notifications |
| Audit & Compliance | Full request logging, SOC2-style reports, data export |

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         CLIENTS / API CONSUMERS                              │
│            (Mobile apps, web apps, services, cron jobs, bots)                │
└─────────────────────────────────┬───────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                       API GATEWAY / PROXY LAYER (Go)                         │
│                                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ TLS Termina- │  │  Request     │  │  Rate Limit  │  │  Auth Token   │  │
│  │ tion & Parse │  │  Enrichment  │  │  (Redis)     │  │  Validation   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └───────────────┘  │
│                                                                             │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │  DECISION ENGINE — sync call to ML service for risk score            │  │
│  │  Actions: ALLOW | THROTTLE | CHALLENGE | BLOCK | SHADOW              │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────┬───────────────────────────┘
                           │                      │
              ┌────────────▼────────┐   ┌────────▼─────────────┐
              │  UPSTREAM API       │   │  EVENT BUS           │
              │  (Protected Service)│   │  (Kafka / Redis      │
              └─────────────────────┘   │   Streams)           │
                                        └────────┬─────────────┘
                                                 │
                    ┌────────────────────────────┬┴────────────────────────┐
                    │                            │                          │
                    ▼                            ▼                          ▼
┌───────────────────────────┐  ┌────────────────────────────┐  ┌──────────────────┐
│   REAL-TIME ML SERVICE    │  │   STREAM PROCESSOR         │  │  AUDIT LOG       │
│   (Python / FastAPI)      │  │   (Python / Faust)         │  │  WRITER          │
│                           │  │                            │  │  (PostgreSQL)    │
│  ┌─────────────────────┐  │  │  • Feature aggregation     │  └──────────────────┘
│  │ Feature Extraction  │  │  │  • Sliding window stats    │
│  │ Pipeline            │  │  │  • Session reconstruction  │
│  └────────┬────────────┘  │  │  • Baseline building       │
│           ▼               │  └────────────┬───────────────┘
│  ┌─────────────────────┐  │               │
│  │ Model Ensemble      │  │               ▼
│  │ • Isolation Forest  │  │  ┌────────────────────────────┐
│  │ • XGBoost (Bot)     │  │  │   BATCH ML PIPELINE        │
│  │ • DistilBERT (Inj.) │  │  │   (Airflow + MLflow)       │
│  │ • LSTM (Sequences)  │  │  │                            │
│  └────────┬────────────┘  │  │  • Model retraining        │
│           ▼               │  │  • Baseline recalculation  │
│  ┌─────────────────────┐  │  │  • Clustering (HDBSCAN)   │
│  │ Explainability      │  │  │  • Drift detection         │
│  │ (SHAP / Attention)  │  │  └────────────────────────────┘
│  └─────────────────────┘  │
└───────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                        LLM INTELLIGENCE LAYER (Python)                        │
│                                                                              │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐  ┌───────────┐  │
│  │ Threat         │  │ Incident       │  │ NL Query       │  │ Policy    │  │
│  │ Summarization  │  │ Reports        │  │ Interface      │  │ Suggest   │  │
│  └────────────────┘  └────────────────┘  └────────────────┘  └───────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                        VECTOR DATABASE (Qdrant)                               │
│                                                                              │
│  • Request sequence embeddings    • Attack pattern similarity search          │
│  • Known-good behavior templates  • Novel attack detection (outliers)         │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                              DATA STORES                                      │
│                                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐   │
│  │ Redis        │  │ PostgreSQL   │  │ TimescaleDB  │  │ MinIO (S3)    │   │
│  │              │  │              │  │              │  │               │   │
│  │ • Counters   │  │ • Users      │  │ • Time-series│  │ • Model       │   │
│  │ • Sessions   │  │ • Policies   │  │   metrics    │  │   artifacts   │   │
│  │ • Features   │  │ • Audit logs │  │ • Request    │  │ • Training    │   │
│  │ • Baselines  │  │ • Incidents  │  │   analytics  │  │   datasets    │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └───────────────┘   │
└──────────────────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────────────────┐
│                    DASHBOARD (React + TailwindCSS)                            │
│                                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐   │
│  │ Live Traffic │  │ Threat Map   │  │ Model Health │  │ AI Chat       │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └───────────────┘   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐   │
│  │ Policies     │  │ Incidents    │  │ XAI Viewer   │  │ Analytics     │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └───────────────┘   │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow

### Request Lifecycle (Happy Path — ALLOW)

```
┌──────────┐
│  CLIENT  │
│          │  POST /api/v1/checkout
│          │  Headers: Authorization: Bearer eyJ...
│          │  Body: { "items": [...] }
└────┬─────┘
     │
     │ ① INCOMING REQUEST
     ▼
┌─────────────────────────────────────────────────────────────┐
│  GATEWAY — REQUEST ENRICHMENT                                │
│                                                             │
│  ② Extract & enrich metadata:                               │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ • IP: 103.21.5.88 → Geo: Mumbai, India                │ │
│  │ • ASN: AS13335 (Cloudflare)                            │ │
│  │ • User ID: usr_7f3a (from JWT decode)                  │ │
│  │ • Endpoint: POST /api/v1/checkout                      │ │
│  │ • TLS Fingerprint: JA3=e7d705a3286e19ea                │ │
│  │ • Payload size: 1.2KB                                  │ │
│  │ • Timestamp: 2026-05-30T14:23:01.442Z                  │ │
│  └────────────────────────────────────────────────────────┘ │
└────────────────────────────┬────────────────────────────────┘
     │
     │ ③ CHECK RATE LIMITS (Redis)
     ▼
┌─────────────────────────────────────────────────────────────┐
│  REDIS — SLIDING WINDOW COUNTERS                             │
│                                                             │
│  rate:usr_7f3a:POST:/checkout → 12/20 per min (within)      │
│  rate:ip:103.21.5.88:global  → 45/100 per min (within)      │
│  rate:usr_7f3a:burst         → 4/10 per 5s (within)         │
└────────────────────────────────┬────────────────────────────┘
     │
     │ ④ ML SCORING (sync, < 10ms)
     ▼
┌─────────────────────────────────────────────────────────────┐
│  ML SERVICE — FEATURE EXTRACTION + INFERENCE                 │
│                                                             │
│  Features built:                                            │
│  {                                                          │
│    "requests_last_60s": 12,                                 │
│    "avg_gap_ms": 4200,                                      │
│    "std_dev_gap_ms": 320,                                   │
│    "historical_avg_rpm": 8,                                 │
│    "current_rpm": 12,                                       │
│    "is_sensitive_endpoint": true,                           │
│    "ip_reputation": 0.7,                                    │
│    "user_age_days": 45                                      │
│  }                                                          │
│                                                             │
│  Model Ensemble:                                            │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────────┐    │
│  │ Anomaly: 0.35│ │ Bot: 0.15   │ │ Sequence: 0.20   │    │
│  └──────┬───────┘ └──────┬───────┘ └────────┬─────────┘    │
│         └────────────────┼───────────────────┘              │
│                          ▼                                  │
│              Weighted Score: 0.245 (LOW RISK)               │
└────────────────────────────────┬────────────────────────────┘
     │
     │ ⑤ DECISION
     ▼
┌─────────────────────────────────────────────────────────────┐
│  DECISION ENGINE                                             │
│                                                             │
│  Score 0.245 + Within rate limit → ALLOW ✓                  │
│                                                             │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ Score Range │ Action                                   │ │
│  │─────────────┼──────────────────────────────────────────│ │
│  │ 0.0 - 0.3  │ ALLOW (relax limits for trusted users)   │ │
│  │ 0.3 - 0.5  │ SHADOW (allow + flag for review)         │ │
│  │ 0.5 - 0.7  │ THROTTLE (reduce rate + 429)             │ │
│  │ 0.7 - 0.85 │ CHALLENGE (re-auth / CAPTCHA)            │ │
│  │ 0.85 - 1.0 │ BLOCK (403 Forbidden)                    │ │
│  └────────────────────────────────────────────────────────┘ │
└──────────────┬──────────────────────────┬───────────────────┘
               │                          │
     ⑥ Forward │                          │ ⑦ Async Event
               ▼                          ▼
┌──────────────────────┐    ┌──────────────────────────────┐
│  UPSTREAM API        │    │  KAFKA EVENT BUS             │
│                      │    │                              │
│  Processes request   │    │  {                           │
│  Returns response    │    │    "request_id": "r_9x",    │
└──────────┬───────────┘    │    "risk_score": 0.245,     │
           │                │    "decision": "ALLOW",      │
           │                │    "features": {...},        │
           ▼                │    "latency_ms": 7           │
┌──────────────────────┐    │  }                           │
│  RESPONSE TO CLIENT  │    └──────────────────────────────┘
│                      │
│  HTTP 200 OK         │    Events feed into:
│  + Rate limit headers│    • Baseline updates
│  X-RateLimit-Limit:20│    • ML retraining
│  X-RateLimit-Remain:8│    • Dashboard
│                      │    • Analytics DB
│  Total overhead: ~12ms│
└──────────────────────┘
```

### Request Lifecycle (BLOCK Path — Rate Limited)

```
┌──────────┐
│  CLIENT  │  Rapid-fire requests (500 rpm from TOR exit node)
└────┬─────┘
     │
     ▼
┌─────────────────────────────────────────────────────────────┐
│  GATEWAY                                                     │
│                                                             │
│  Redis counter: 501/100 → EXCEEDED                          │
│  ML risk score: 0.92 → CRITICAL                             │
│  IP reputation: TOR exit node                               │
│  Behavioral deviation: 16x normal rate                      │
│                                                             │
│  Decision: BLOCK 🚫                                          │
│  (Does NOT forward to upstream)                             │
└────────────────────────────┬────────────────────────────────┘
     │
     ▼
┌──────────────────────────────────────────────────────────────┐
│  RESPONSE TO CLIENT                                          │
│                                                              │
│  HTTP 429 Too Many Requests                                  │
│  {                                                           │
│    "error": "rate_limited",                                  │
│    "message": "Request blocked. Try again in 45 seconds.",   │
│    "retry_after": 45,                                        │
│    "request_id": "r_abc123"                                  │
│  }                                                           │
│                                                              │
│  Headers:                                                    │
│  Retry-After: 45                                             │
│  X-RateLimit-Limit: 14  (reduced due to high risk)           │
│  X-RateLimit-Remaining: 0                                    │
└──────────────────────────────────────────────────────────────┘

     Meanwhile (async):
     • Incident created
     • Alert sent to Slack/PagerDuty
     • LLM generates threat summary
     • IP added to temporary blocklist
```

---

## Intelligent Rate Limiter

### How It Differs from Traditional Rate Limiting

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  TRADITIONAL:  "Is this request over the fixed limit?"  →  YES / NO        │
│                                                                             │
│  AISHIELD:     "Is this client behaving like ITSELF?"   →  CONFIDENCE      │
│                                                                             │
│  A cron job doing 1000 rpm is FINE if that's its baseline.                  │
│  A human doing 10 rpm is SUSPICIOUS if they normally do 2.                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Client Classification

The system classifies each client into a type and applies appropriate policies:

```
┌──────────────────┬────────────┬────────────┬─────────────────────────────┐
│ Client Type      │ Rate Limit │ Burst      │ Detection Signals           │
├──────────────────┼────────────┼────────────┼─────────────────────────────┤
│ HUMAN_BROWSER    │ 60/min     │ 10/5s      │ Session cookies, varied     │
│                  │            │            │ timing, browser UA          │
│ HUMAN_MOBILE     │ 40/min     │ 8/5s       │ Mobile UA, bursty pattern   │
│ AUTOMATED_SERVICE│ 1800/min   │ 60/5s      │ API key, periodic timing,   │
│                  │            │            │ no session, custom UA       │
│ MALICIOUS_BOT    │ 0/min      │ 0          │ Spoofed headers, attack     │
│                  │            │            │ patterns, TOR/proxy         │
└──────────────────┴────────────┴────────────┴─────────────────────────────┘
```

### Cron Job / Automation Handling

```
Normal cron (30 rpm, steady):
  → Classification: AUTOMATED_SERVICE
  → Baseline learned over 7 days
  → Risk score: 0.02
  → Decision: ALLOW (no overhead)

Same cron, compromised (500 rpm, new endpoints, TOR IP):
  → Deviation score: 0.94 (EXTREME)
  → Risk score: 0.95
  → Decision: BLOCK + incident + key revocation alert
```

### Graduated Response

```
Level 1: SHADOW    (score 0.3-0.5)  → Allow + flag for review
Level 2: THROTTLE  (score 0.5-0.7)  → Reduce to 50% rate + 429 for excess
Level 3: CHALLENGE (score 0.7-0.85) → Require re-authentication
Level 4: BLOCK     (score 0.85+)    → Hard deny + incident created
```

---

## AI/ML Models

| Model | Purpose | Algorithm | Latency |
|-------|---------|-----------|---------|
| Anomaly Detector | Unusual traffic patterns | Isolation Forest / Autoencoder | ~3ms |
| Bot Classifier | Human vs bot | XGBoost / LightGBM | ~2ms |
| Injection Detector | SQLi, XSS, prompt injection | Fine-tuned DistilBERT | ~5ms |
| Sequence Model | Attack chain detection | LSTM / small Transformer | ~4ms |
| Embedding Model | Request similarity | Sentence-BERT variant | ~3ms |
| Drift Detector | Model staleness | KL Divergence / PSI | Batch |

### ML Inference Pipeline

```
Request Context ──▶ Feature Extraction ──▶ Model Ensemble ──▶ Risk Score
                         │                       │                 │
                         ▼                       ▼                 ▼
                    Redis (cached          Weighted avg        Explanation
                    features)             of all models       (SHAP values)
```

---

## Tech Stack

| Layer | Technology | Reasoning |
|-------|-----------|-----------|
| Gateway | Go | Low latency, strong concurrency, great HTTP stdlib |
| ML Service | Python + FastAPI | ML ecosystem, model serving, rapid iteration |
| Event Bus | Kafka / Redis Streams | Decoupling, replay capability, scalability |
| Stream Processing | Faust (Python) | Real-time feature aggregation |
| Batch ML | Airflow + MLflow | Orchestration, experiment tracking, versioning |
| LLM | OpenAI API / Ollama | Summarization, NL queries, policy suggestions |
| Vector DB | Qdrant | Embedding search, self-hosted, open source |
| Cache & Counters | Redis | Atomic operations, sub-ms latency |
| OLTP Database | PostgreSQL | Reliability, JSONB support, mature ecosystem |
| Analytics DB | TimescaleDB | Time-series queries at scale, PostgreSQL compatible |
| Object Store | MinIO | S3-compatible, model artifacts, training data |
| Dashboard | React + TailwindCSS | Modern UI, fast development |
| Containerization | Docker Compose → K8s | Local dev → production |
| CI/CD | GitHub Actions | Standard, free for open source |
| Observability | Prometheus + Grafana | Industry standard metrics and dashboards |

---

## Phase-Wise Development

### Phase 1: API Gateway + Redis Rate Limiter (Week 1-3)

**Goal:** A working reverse proxy with intelligent rate limiting.

```
gateway/
├── cmd/
│   └── server/
│       └── main.go                 — HTTP server + reverse proxy
├── internal/
│   ├── middleware/
│   │   ├── enrichment.go           — IP geo, JWT decode, header extraction
│   │   ├── rate_limiter.go         — Sliding window (Redis sorted sets)
│   │   └── decision_engine.go      — Allow/throttle/block logic
│   ├── config/
│   │   └── policies.go             — Load YAML rate limit policies
│   └── models/
│       └── request_context.go      — Enriched request struct
├── configs/
│   └── policies.yaml               — Rate limit rules per endpoint
├── docker-compose.yml              — Gateway + Redis + mock upstream
├── Makefile
└── go.mod
```

**Deliverables:**
- Reverse proxy forwarding to upstream API
- Request enrichment (IP geolocation, JWT claims, headers)
- Sliding window rate limiting (per-user, per-IP, per-endpoint)
- Proper 429 responses with `Retry-After` and `X-RateLimit-*` headers
- YAML-based policy configuration
- Structured JSON logging
- Prometheus metrics endpoint
- Docker Compose for local development

**Demo:** Load test with `hey` or `wrk`, show requests getting throttled after threshold.

---

### Phase 2: ML Scoring Service (Week 4-6)

**Goal:** Transform fixed rate limiter into an adaptive, ML-powered system.

```
ml-service/
├── app/
│   ├── main.py                     — FastAPI application
│   ├── api/
│   │   ├── score.py                — POST /score (sync inference)
│   │   └── health.py               — Model health endpoint
│   ├── features/
│   │   ├── extractor.py            — Build feature vector from request
│   │   └── store.py                — Redis feature cache (historical)
│   ├── models/
│   │   ├── anomaly.py              — Isolation Forest
│   │   ├── bot_classifier.py       — XGBoost human vs bot
│   │   ├── injection_detector.py   — DistilBERT fine-tuned
│   │   └── ensemble.py             — Weighted score aggregation
│   ├── explainability/
│   │   └── shap_explainer.py       — SHAP values for decisions
│   └── config.py
├── training/
│   ├── generate_synthetic_data.py  — Create training datasets
│   ├── train_anomaly.py
│   ├── train_bot.py
│   └── evaluate.py                 — Model evaluation metrics
├── models/                         — Saved model artifacts (.pkl, .pt)
├── tests/
├── Dockerfile
└── requirements.txt
```

**Deliverables:**
- FastAPI service with `/score` endpoint (< 10ms response)
- Feature extraction pipeline (timing, frequency, behavioral signals)
- Trained Isolation Forest for anomaly detection
- Trained XGBoost for bot classification
- Ensemble scoring with configurable weights
- SHAP-based explainability for every decision
- Gateway integration (sync HTTP call with fallback)
- Synthetic data generator for training
- Model versioning with MLflow

**Demo:** Same user gets different limits based on behavior. Bot-like patterns flagged automatically.

---

### Phase 3: Event Pipeline + Baseline Learning (Week 7-8)

**Goal:** Give the system memory — learn per-client baselines over time.

```
event-processor/
├── app/
│   ├── main.py                     — Kafka/Redis Streams consumer
│   ├── aggregators/
│   │   ├── baseline.py             — Rolling stats (mean, stddev per client)
│   │   ├── session.py              — Reconstruct request sequences
│   │   ├── classifier.py           — Client type classification
│   │   └── counters.py             — Real-time feature aggregation
│   ├── storage/
│   │   ├── timescale.py            — Write analytics to TimescaleDB
│   │   └── redis_baseline.py       — Store baselines in Redis
│   └── config.py
├── migrations/
│   ├── 001_create_events.sql
│   ├── 002_create_baselines.sql
│   ├── 003_create_clients.sql
│   └── 004_create_incidents.sql
├── Dockerfile
└── requirements.txt
```

**Deliverables:**
- Async event emission from gateway (non-blocking)
- Kafka consumer processing every request event
- Per-client baseline building (observation → learning → trusted)
- Client classification engine (human/automated/malicious)
- Behavioral deviation scoring (current vs historical)
- TimescaleDB for time-series analytics
- Service account registration API
- Auto-learning for unregistered clients (7-day ramp)

**Demo:** New client goes through observation → baseline → trusted. Behavior change triggers alert.

---

### Phase 4: LLM Intelligence Layer (Week 9-10)

**Goal:** Add natural language interaction and AI-powered insights.

```
llm-service/
├── app/
│   ├── main.py                     — FastAPI application
│   ├── api/
│   │   ├── explain.py              — Why was request X flagged?
│   │   ├── summarize.py            — Incident summarization
│   │   ├── chat.py                 — Natural language query interface
│   │   └── suggest.py              — AI policy recommendations
│   ├── prompts/
│   │   ├── explain.jinja2          — Explanation prompt template
│   │   ├── summarize.jinja2        — Summary prompt template
│   │   ├── query.jinja2            — NL-to-SQL prompt template
│   │   └── policy.jinja2           — Policy suggestion template
│   ├── rag/
│   │   ├── embeddings.py           — Embed request patterns
│   │   ├── vector_store.py         — Qdrant client
│   │   └── retriever.py            — Similarity search
│   └── tools/
│       └── query_builder.py        — Convert NL to analytics queries
├── Dockerfile
└── requirements.txt
```

**Deliverables:**
- Explainability endpoint: human-readable block reasons
- Incident summarization (auto-generated reports)
- Chat interface: "Show me suspicious activity from Asia today"
- Policy suggestion engine based on observed patterns
- Vector embeddings for request sequence clustering
- Qdrant integration for similarity search
- Novel attack detection (outliers from known clusters)
- RAG pipeline for contextual threat analysis

**Demo:** Ask questions in plain English, get security insights. AI explains why a request was blocked.

---

### Phase 5: Dashboard + Production Polish (Week 11-12)

**Goal:** Make everything visible and production-ready.

```
dashboard/
├── src/
│   ├── pages/
│   │   ├── LiveTraffic.tsx         — Real-time request stream (WebSocket)
│   │   ├── ThreatMap.tsx           — Geographic threat visualization
│   │   ├── Incidents.tsx           — Incident list + AI summaries
│   │   ├── Policies.tsx            — CRUD + AI suggestions
│   │   ├── Models.tsx              — ML model health & drift metrics
│   │   ├── Chat.tsx                — LLM query interface
│   │   └── Analytics.tsx           — Charts, reports, trends
│   ├── components/
│   │   ├── RiskGauge.tsx           — Real-time risk score widget
│   │   ├── ExplainCard.tsx         — XAI visualization (SHAP)
│   │   ├── TrafficChart.tsx        — Time-series traffic graph
│   │   └── AlertFeed.tsx           — Live alert notifications
│   └── hooks/
│       └── useWebSocket.ts         — Real-time data subscription
├── public/
├── package.json
└── Dockerfile

infra/
├── docker-compose.prod.yml         — Full stack production compose
├── kubernetes/
│   ├── gateway-deployment.yaml
│   ├── ml-service-deployment.yaml
│   └── ingress.yaml
├── monitoring/
│   ├── prometheus.yml
│   ├── grafana-dashboards/
│   └── alertmanager.yml
└── github-actions/
    ├── ci.yml                      — Lint, test, build
    └── cd.yml                      — Deploy pipeline
```

**Deliverables:**
- React dashboard with real-time WebSocket updates
- Live traffic monitor with filtering
- Geographic threat map
- Model health dashboard (precision, recall, drift indicators)
- AI chat interface for querying security events
- Incident management UI with timeline view
- Policy management with AI suggestions
- Prometheus + Grafana observability stack
- Kubernetes manifests for production deployment
- GitHub Actions CI/CD pipeline
- Comprehensive API documentation
- Architecture decision records (ADRs)
- Demo video / walkthrough

**Demo:** Full end-to-end: traffic flows, threats detected, AI explains, dashboard shows everything live.

---

## Getting Started

### Prerequisites

- Go 1.22+
- Python 3.11+
- Docker & Docker Compose
- Node.js 20+ (for dashboard)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/AIShield-Gateway.git
cd AIShield-Gateway

# Start all services
docker-compose up -d

# Gateway runs on :8080
# ML Service runs on :8000
# Dashboard runs on :3000

# Test the gateway
curl -X POST http://localhost:8080/api/v1/test \
  -H "Authorization: Bearer test-token" \
  -H "Content-Type: application/json" \
  -d '{"message": "hello"}'

# Check rate limit headers in response
# X-RateLimit-Limit: 60
# X-RateLimit-Remaining: 59
# X-RateLimit-Reset: 1717078234
```

### Development

```bash
# Run gateway locally
cd gateway && make run

# Run ML service locally
cd ml-service && pip install -r requirements.txt && uvicorn app.main:app --reload

# Run dashboard locally
cd dashboard && npm install && npm run dev

# Run tests
make test-all
```

---

## API Reference

### Gateway (Transparent Proxy)

All requests to the protected API pass through the gateway transparently. The gateway adds response headers:

```
X-RateLimit-Limit: 60          — Current limit for this client
X-RateLimit-Remaining: 45      — Requests remaining in window
X-RateLimit-Reset: 1717078234  — Unix timestamp when window resets
X-Request-Id: req_abc123       — Unique request identifier
```

### Platform Management API

```
POST   /platform/auth/login              — Authenticate
GET    /platform/traffic/live            — WebSocket live feed
GET    /platform/threats/active          — Active threats
GET    /platform/incidents               — List incidents
POST   /platform/policies               — Create policy
POST   /platform/ai/chat                — Natural language query
GET    /platform/ai/explain/:requestId  — Explain a decision
GET    /platform/models/health          — Model metrics
POST   /platform/service-accounts       — Register automation client
```

---

## Project Structure (Final)

```
AIShield-Gateway/
├── gateway/                 — Go reverse proxy + rate limiter
├── ml-service/              — Python ML inference service
├── event-processor/         — Kafka consumer + baseline builder
├── llm-service/             — LLM intelligence layer
├── dashboard/               — React frontend
├── infra/                   — Docker, K8s, CI/CD, monitoring
├── docs/                    — Architecture docs, ADRs
├── scripts/                 — Utility scripts, data generators
├── docker-compose.yml       — Local development stack
├── Makefile                 — Top-level commands
└── README.md
```

---

## License

MIT

---

## Contributing

Contributions welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting PRs.
