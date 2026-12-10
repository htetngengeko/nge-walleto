# nge-walleto
A small, lightweight e-wallet built as a personal coding and architecture practice project.

> **nge-walleto** *(Burmese: ငယ် / "nge" = small, young)* is a lightweight mini e-wallet built as a hands-on full-stack software engineering  project.

It is designed to explore and implement core digital payment workflows—including user wallet management, balance tracking, peer-to-peer transfers, and transaction ledger history—from the ground up.

---

## Tech Stack

* **Backend:** Java, Spring Boot (Spring Web, Spring Data JPA, Spring Security)
* **Frontend:** React, Vite, Tailwind CSS
* **Database:** PostgreSQL / MySQL *(Update with your preferred DB)*
* **DevOps & Containerization:** Docker, Docker Compose

---

## Features (Planned)

- [ ] **Account & Wallet:** Keycloak-based registration and login (OAuth2 / JWT), with a wallet created automatically on first login
- [ ] **Top-Up (Cash-In):** Simulated top-up, recorded as a double-entry ledger transaction
- [ ] **P2P Transfers:** Wallet-to-wallet transfers by recipient phone number
- [ ] **Transaction History:** Paginated, filterable ledger with debit/credit entries, timestamps and transaction references
- [ ] **Transaction Safety:** Atomic DB transactions, pessimistic locking with consistent lock ordering, idempotency keys
- [ ] **Bill Payment:** Adapter pattern for mock providers (TelcoA, ISP-B) with a Redis-cached service list
- [ ] **Event-driven Notifications:** Kafka events with retries and a dead-letter topic
- [ ] **Receipts:** S3 upload with presigned URLs
- [ ] **AI Insights:** Spending explanations with Spring AI

---
