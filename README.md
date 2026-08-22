# Muhammad Umer Saleh

**Backend engineer.** Node.js, PostgreSQL, and the security work most projects skip.

Based in Madinah, Saudi Arabia (GMT+3). I build server-side systems end to end — APIs, data models, authentication, tests, and the containers they ship in. Security is where I go deepest: I like systems whose guarantees still hold when you assume the attacker already has the database.

---

## What I'm building

### [Citadel Zero](https://github.com/Umer-Saleh/Citadel-Zero) — zero-knowledge password manager

The server never receives your master password, any encryption key, or any plaintext. Hand an attacker the entire database and they get nothing readable.

- Envelope encryption, so changing a password re-wraps 32 bytes instead of re-encrypting the vault
- Refresh-token rotation with reuse detection — a replayed token kills the whole session family
- TOTP two-factor, recovery keys, and a recovery flow that works without the server being able to reset anything
- 143 tests, including an adversarial suite that asserts attacks *fail*
- Docker Compose, GitHub Actions CI

The part I'd actually read is the [threat model and accepted limitations](https://github.com/Umer-Saleh/Citadel-Zero#threat-model) — what the design defends against, and the attacks it knowingly loses to.

`Node.js` `Express` `PostgreSQL` `React` `Argon2id` `AES-256-GCM` `Docker`

### [CyberGuard Analytics](https://github.com/Umer-Saleh/CyberGuard-Analytics) — stochastic intrusion risk modelling

Attacks don't arrive on a schedule, so this models them as a Poisson process feeding a four-state continuous-time Markov chain. Gillespie simulation, Monte Carlo runs, and reliability metrics — MTBF, availability, failure rate — behind a FastAPI service and a React dashboard.

`Python` `FastAPI` `NumPy` `SciPy` `React` `TypeScript`

### Hirely — AI-driven mock interview platform

Final year project, built with a team of four over a full academic year. I owned the backend across the interview pipeline — session creation, response capture, scoring, report generation — and co-developed the LSTM engagement model exported to ONNX for inference.

`Next.js` `PostgreSQL` `Prisma` `Python` `ONNX`

---

## Working with

- **Backend** — Node.js · Express · FastAPI · REST API design · JWT · rate limiting
- **Data** — PostgreSQL · Prisma · migrations · transactions · indexing
- **Security** — Argon2id · AES-256-GCM · HKDF · envelope encryption · TOTP · threat modelling
- **Frontend** — React · Next.js · Vite · TypeScript
- **Delivery** — Docker · GitHub Actions · pytest · Vitest · Playwright

---

## Elsewhere

Open to backend and full-stack roles — remote (GMT+3, full overlap with EU/UK and US East Coast mornings) or on-site in Saudi Arabia. Family Iqama holder, eligible for sponsorship transfer; available as an independent contractor.

Software Engineering, NED University Karachi · [LinkedIn](https://linkedin.com/in/umer-saleh-dev) · umersaleh990@gmail.com
