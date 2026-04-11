---
name: system-architecture
description: Senior Architect protocol for designing distributed systems, capacity estimation, and tech stack selection. Use when creating architecture blueprints or analyzing system trade-offs.
allowed-tools:
  - read
  - write
  - glob
  - terminal
---

# Skill: System Architecture & Distributed Design

## 1. Requirement Autonomy (The MVP Rule)
If the user's prompt is high-level (e.g., "Build a grocery store"), do not stall by asking for features. Autonomously define a **Minimum Viable Product (MVP)** including:
* **Core UI:** Catalog browsing, search, and category filtering.
* **Transaction Logic:** Shopping cart, simulated checkout, and order history.
* **Back-Office:** Inventory management and basic admin dashboard.
* **Safety:** User authentication and stateless session management.

## 2. Capacity Estimation (The Math)
Don't guess; calculate traffic and storage requirements before selecting a database:
* **Traffic:** Design for **10k DAU** (Daily Active Users).
* **QPS Calculation:** $10,000 / 86,400 \approx 0.1 \text{ average QPS}$. Assume peak load is 10-20x average ($\approx 1-2 \text{ QPS}$).
* **Storage:** 1,000 products ($2\text{KB each}$) + 10k orders/month ($5\text{KB each}$) $\approx$ **50-100MB/year growth**.
* **Cache:** Identify hot data (e.g., the top 20% of products) for caching strategies.

## 3. High-Level Design Patterns
All blueprints must adhere to the **Stateless Layered Architecture**:



* **Client Layer:** React/Vite + Tailwind (Component-based UI).
* **API Gateway:** Handled via Backend Routes (Node.js/FastAPI).
* **Service Layer:** Business logic MUST be isolated from route controllers.
* **Data Layer:** Relational DB (PostgreSQL) for ACID transactions; Redis for catalog caching.

## 4. Database Strategy
* **SQL vs. NoSQL:** Default to **PostgreSQL** for e-commerce or financial data where ACID transactions are non-negotiable.
* **Schema Design:** Use **3rd Normal Form (3NF)**.
* **Security:** Every table must use **UUID v4** as the primary key. Never expose auto-incrementing integers.
* **Auditing:** Every table must have `created_at` and `updated_at` timestamps.

## 5. Scalability & Reliability
* **Statelessness:** No session data should live on the server; use JWTs or external caches.
* **Fault Isolation:** Implement "Circuit Breakers." If the DB is down, the frontend should still render a cached catalog.
* **CORS Policy:** Backend MUST explicitly whitelist the frontend origin (e.g., `localhost:5173`).

## 6. Blueprint Requirements (`docs/architecture_blueprint.md`)
The resulting blueprint is the **Single Source of Truth** and must contain:
1.  **MVP Scope:** Clear feature list.
2.  **Tech Stack:** Specific versions and rationale.
3.  **Data Model:** ER Diagram or text-based table/relationship map.
4.  **API Roadmap:** List of RESTful endpoints, methods, and auth requirements.
5.  **Environment Setup:** Necessary `.env` keys (e.g., `DATABASE_URL`, `JWT_SECRET`).

---
**Standard:** Maintain modularity. If a component logic exceeds 200 lines, specify a refactor into sub-components.