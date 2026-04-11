---
name: database-modeling
description: Senior Data Engineer protocol for relational schema design, data normalization, and integrity. Use when defining models, writing migrations, or designing data relationships.
allowed-tools:
  - read
  - write
  - terminal
---

# Skill: Database Modeling & Data Integrity

## 1. Structural Standards
All relational schemas must adhere to **Third Normal Form (3NF)** unless denormalization is explicitly required for high-read performance (e.g., analytics).
* **Naming Conventions:**
    * **Tables:** `snake_case` and **plural** (e.g., `user_profiles`, `order_items`).
    * **Columns:** `snake_case` and **singular** (e.g., `first_name`, `is_active`).
* **Primary Keys:** You MUST use **UUID v4** as the primary key for every table. 
    * *Rationale:* Prevents ID enumeration/scraping and simplifies horizontal scaling/sharding.

## 2. Integrity & Constraints
Never rely on application logic alone for data safety; enforce it at the database level:
* **Required Fields:** Use `NOT NULL` for any field essential to the business logic.
* **Uniqueness:** Apply `UNIQUE` constraints to identifiers like emails, usernames, or SKUs.
* **Auditability:** Every table must include:
    * `created_at`: TIMESTAMP WITH TIMEZONE DEFAULT NOW()
    * `updated_at`: TIMESTAMP WITH TIMEZONE DEFAULT NOW()
* **Foreign Keys:** Explicitly define `REFERENCES` with appropriate `ON DELETE` behavior (usually `CASCADE` for items belonging to a parent, or `SET NULL` for optional relations).

## 3. Performance & Indexing
Design for speed from day one:
* **Index Strategy:** Create indexes for columns frequently used in `JOIN`, `WHERE`, or `ORDER BY` clauses.
* **Composite Indexes:** Use composite indexes for queries filtering by multiple columns (e.g., `[user_id, status]`).
* **Constraints:** Use `CHECK` constraints for value ranges (e.g., `price >= 0`).

## 4. Seeding & Mock Data
The **Backend Engineer** is responsible for providing a `seed` script. 
* **Quality:** Seed data must be realistic (e.g., using "Bread" and "Milk" for a grocery store, not "Test 1").
* **Volume:** Provide at least 5-10 records per table to allow the Frontend Engineer to test layout responsiveness.

## 5. Schema Handoff
Models must be mapped to **API Schemas** (Zod, Pydantic, etc.) to ensure that internal database fields (like password hashes) are NEVER exposed to the client.



---
**Constraint:** Do not write raw SQL unless the project explicitly forbids an ORM. Always prefer migrations (Prisma, Alembic, Sequelize) to ensure the schema is version-controlled.