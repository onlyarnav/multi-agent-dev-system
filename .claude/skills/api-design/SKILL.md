---
name: api-design
description: Global standards for RESTful API architecture, JSON response structures, and Frontend-Backend integration protocols. Use this to ensure a flawless system handshake.
allowed-tools:
  - read
  - write
---
# Skill: API Design Standards & Integration Handshake

## 1. The Uniform Response Envelope
To ensure the Frontend Engineer can build predictable data-fetching logic, ALL API responses must follow this exact JSON structure:

```json
{
  "success": boolean,
  "data": object | array | null, 
  "error": {
    "message": string,
    "code": string
  } | null
}
````

- **Rule:** If the result is a list/collection, return `"data": []` (empty array) rather than `null` to prevent frontend mapping errors.

## 2. RESTful Verb & Path Standards

Use standard HTTP methods to define the intent of every request:

- **GET:** Retrieve resources (Idempotent).
    
- **POST:** Create a new resource. Must return `201 Created`.
    
- **PUT/PATCH:** Update an existing resource.
    
- **DELETE:** Remove a resource. Returns `204 No Content` or `200 OK`.
    
- **Paths:** Use plural nouns for resources (e.g., `/api/products`, not `/api/get-product`).
    

## 3. Status Code Protocol

Use specific HTTP codes so the Frontend and QA agents can react with precision:

- **201 Created:** Successful resource creation.
    
- **400 Bad Request:** Client-side validation failed (e.g., missing field).
    
- **401 Unauthorized:** Authentication is required or has failed.
    
- **403 Forbidden:** Authenticated but lacks required permissions for the resource.
    
- **404 Not Found:** Resource does not exist in the database.
    
- **422 Unprocessable Entity:** Semantic errors (e.g., "Email already registered").
    
- **500 Internal Server Error:** Unexpected backend crash.
    

## 4. The CORS & Security Handshake

- **CORS:** The Backend MUST explicitly whitelist the Frontend origin. In development, this is typically `http://localhost:5173` (Vite).
    
- **Content-Type:** Always use `application/json` for both requests and responses.
    
- **Auth:** Default to **JWT (JSON Web Tokens)** passed in the `Authorization: Bearer <token>` header.
    

## 5. Contract Documentation (`docs/api_contract.md`)

The **Backend Engineer** MUST generate an API Contract that serves as the "Source of Truth" for the **Frontend Engineer**.

The contract must include:

- Full endpoint URL and Method.
    
- Required Request Headers (e.g., Auth).
    
- Request Body Schema (JSON).
    
- Sample Success Response.
    
- Sample Error Response.
    

---

**Constraint:** Do not change an API signature without updating the `api_contract.md`. If a fetch fails, the QA agent will verify the implementation against this contract first.