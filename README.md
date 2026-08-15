# Muhammad Umer Saleh

**Backend engineer.** Node.js, PostgreSQL, and the security work most projects skip.

Software Engineering graduate from NED University, based in Madinah, Saudi Arabia. I build server-side systems end to end — APIs, data models, authentication, tests, and the containers they ship in. Security is where I go deepest: I like systems whose guarantees still hold when you assume the attacker already has the database.

---

## What I'm building

### [Citadel Zero](https://github.com/Umer-Saleh/citadel-zero) — zero-knowledge password manager
The server never receives your master password, any encryption key, or any plaintext. Hand an attacker the entire database and they get nothing readable.

- Envelope encryption, so changing a password re-wraps 32 bytes instead of re-encrypting the vault
- Refresh-token rotation with reuse detection — a replayed token kills the whole session family
- TOTP two-factor, recovery keys, and a recovery flow that works without the server being able to reset anything
- 143 tests, including an adversarial suite that asserts attacks *fail*
- Docker Compose, GitHub Actions CI

The [design notes](https://github.com/Umer-Saleh/citadel-zero/blob/main/docs/DESIGN.md) are the part I'd actually read — the threat model, the alternatives I rejected, and the bugs I hit along the way.

`Node.js` `Express` `PostgreSQL` `React` `Argon2id` `AES-256-GCM` `Docker`

### [CyberGuard Analytics](https://github.com/Umer-Saleh/CyberGuard-Analytics) — stochastic intrusion risk modelling
Attacks don't arrive on a schedule, so this models them as a Poisson process feeding a four-state continuous-time Markov chain. Gillespie simulation, Monte Carlo runs, and reliability metrics — MTBF, availability, failure rate — behind a FastAPI service and a React dashboard.

`Python` `FastAPI` `NumPy` `SciPy` `React` `TypeScript`

---

## Working with

**Backend** Node.js · Express · FastAPI · REST API design · JWT · rate limiting
**Data** PostgreSQL · Prisma · migrations · transactions · indexing
**Security** Argon2id · AES-256-GCM · HKDF · envelope encryption · TOTP · threat modelling
**Frontend** React · Next.js · Vite · TypeScript
**Delivery** Docker · GitHub Actions · pytest · Vitest · Playwright

---

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/umer-saleh-162922250/) · umersaleh990@gmail.com

Open to backend and full-stack roles — remote, or on-site in Saudi Arabia.# Umer-Saleh
