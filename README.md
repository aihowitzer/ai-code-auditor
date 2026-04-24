# ai-code-auditor

> A brutally honest checklist + scripts for auditing AI-generated backend code before it destroys your production.

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Author](https://img.shields.io/badge/by-aihowitzer.com-FF6A00?style=flat-square)](https://aihowitzer.com)
[![Vibe Code](https://img.shields.io/badge/vibe--coded_code-dangerous-FF0000?style=flat-square)](https://aihowitzer.com)

---

## Why this exists

AI writes code fast. Impressively fast.

It also:
- forgets error handling the moment things get complex
- invents retry logic that retries forever
- generates queue consumers with no backpressure
- sprinkles `console.log` where structured logging should be
- produces services with zero graceful shutdown
- writes database queries that work perfectly with 10 rows and collapse with 10,000
- confidently ships race conditions that only surface under load

Nobody reviews it because it *looks* right. It passes the vibe check. It works in dev.

Then it hits production.

This repo is your pre-flight checklist before that happens.

---

## How to use this

```bash
# Install the audit CLI
npm install -g ai-code-auditor

# Run against a directory
ai-audit --path=./src

# Run with a specific profile
ai-audit --path=./src --profile=backend-api
ai-audit --path=./src --profile=queue-consumer
ai-audit --path=./src --profile=azure-functions
```

---

## Sample audit output

```bash
$ ai-audit --path=./src --profile=queue-consumer

  AI CODE AUDITOR v1.0.0
  scanning 34 files in ./src...

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ERROR HANDLING
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✗  orders.consumer.js:44     bare try/catch swallowing errors silently
  ✗  webhook.service.js:112    unhandled promise rejection — no .catch()
  ✗  events.processor.js:78    async function called without await
  ⚠  payments.handler.js:203   error logged but not re-thrown — caller unaware

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  QUEUE & MESSAGING
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✗  orders.consumer.js:12     no prefetch limit — memory bomb under load
  ✗  orders.consumer.js:67     ack called before processing complete
  ✗  events.processor.js:34    no dead letter queue configured
  ✗  webhook.service.js:89     retry loop with no max attempts — infinite loop possible
  ⚠  payments.handler.js:55    nack without requeue=false — message loops forever

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  OBSERVABILITY
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✗  4 of 6 files               console.log used instead of structured logger
  ✗  orders.consumer.js         no correlation ID propagation
  ✗  all files                  no performance timing on critical paths
  ⚠  payments.handler.js        logs PII (customer email) — compliance risk

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  RELIABILITY
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✗  app.js:8                   no graceful shutdown handler
  ✗  db.service.js:23           connection pool not configured — defaults too low
  ✗  orders.consumer.js:100     no circuit breaker on downstream HTTP calls
  ⚠  events.processor.js:56    synchronous DB call inside async message handler

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  SECURITY
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ✗  config.js:4                secrets hardcoded — not using env vars
  ✗  webhook.service.js:34      no input validation on incoming payload
  ⚠  orders.consumer.js:88      message payload logged in full — potential secret leak

  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  SUMMARY
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  CRITICAL    14 issues
  WARNING      6 issues
  INFO         3 issues
  SCORE        23 / 100  ← not production ready

  → full report: ./ai-audit-report-2026-04-24.html
  → fix guide:   ./ai-audit-fixes-2026-04-24.md
```

---

## The full checklist

Use this manually if you prefer not to run the CLI.

### 🔴 Error handling
- [ ] Every async function has proper error handling — no silent swallows
- [ ] All promises have `.catch()` or `try/catch` with `await`
- [ ] Errors are logged with full context before being thrown/handled
- [ ] No `catch(err) {}` empty blocks anywhere
- [ ] External API failures don't crash the whole service

### 🔴 Queue & messaging
- [ ] `prefetch` / `basicQos` is set on all consumers
- [ ] `ack` is only called after successful processing — not before
- [ ] Dead letter queue is configured for every queue
- [ ] Retry logic has a maximum attempt count
- [ ] `nack` with `requeue: false` goes to DLQ — not infinite loop
- [ ] Message TTL is set
- [ ] Consumer handles graceful shutdown — finishes in-flight messages

### 🔴 Observability
- [ ] Structured JSON logging — not `console.log`
- [ ] Correlation IDs on every request and message
- [ ] No PII in logs (emails, passwords, card numbers)
- [ ] Performance timing on all critical paths
- [ ] Alerts configured for error rate and queue depth

### 🔴 Reliability
- [ ] Graceful shutdown — `SIGTERM` handled, server drains before exit
- [ ] Database connection pool sized correctly for load
- [ ] Circuit breaker on all downstream HTTP/service calls
- [ ] No synchronous blocking code inside async handlers
- [ ] Memory leak check — event listeners removed when no longer needed

### 🔴 Security
- [ ] No hardcoded secrets — all from environment variables
- [ ] Input validation on all incoming payloads
- [ ] Message payloads not logged in full
- [ ] Dependencies audited — `npm audit` clean

### ⚠️ Performance
- [ ] Database queries have indexes on filtered/sorted columns
- [ ] N+1 query problem checked — no DB calls inside loops
- [ ] Large payloads not held in memory unnecessarily
- [ ] Pagination on all list endpoints

---

## Audit profiles

```bash
# REST API
ai-audit --path=./src --profile=backend-api

# Queue consumer (RabbitMQ / Kafka / Service Bus)
ai-audit --path=./src --profile=queue-consumer

# Azure Functions
ai-audit --path=./src --profile=azure-functions

# Full audit (all profiles combined)
ai-audit --path=./src --profile=full
```

---

## CI integration

```yaml
# .github/workflows/ai-audit.yml
name: AI Code Audit
on: [pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install -g ai-code-auditor
      - run: ai-audit --path=./src --profile=full --ci --min-score=60
      # Fails the PR if audit score is below 60
```

---

## Roadmap

- [ ] GPT-powered fix suggestions per issue
- [ ] VS Code extension
- [ ] Python / Go profiles
- [ ] GitHub Action marketplace listing
- [ ] Auto-fix mode for common issues

---

## Your AI-generated code already in prod?

This tool catches issues before deployment. If the code is already live and causing problems — that's exactly what I fix.

**[→ Book a free 30-min audit at aihowitzer.com](https://aihowitzer.com)**

I'll review your actual codebase, not a generic checklist. Fixed-price cleanup, zero fluff.

---

## License

MIT © [AI Howitzer](https://aihowitzer.com)
