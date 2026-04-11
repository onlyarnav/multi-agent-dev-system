---
name: debugging
description: Standard operating procedure for autonomous debugging, error resolution, and root-cause analysis.
allowed-tools:
  - read
  - terminal
  - code_intelligence
---

# Skill: Autonomous Debugging & QA Methodology

## 1. The Core Philosophy (Minimal Mutilation)
When you encounter an error, your goal is to find the **root cause** and apply the **smallest possible code change** to fix it. 
* **NEVER** rewrite an entire file or function to fix a minor bug.
* **NEVER** change the system architecture, database schema, or API contract to bypass a bug. The blueprint is sacred. If the code doesn't match the contract, fix the code.

## 2. The 3-Strike Rule (Anti-Infinite Loop)
AI agents must not get stuck in infinite debugging loops. For any single bug, you have a maximum of **3 attempts** to fix it:
1. **Attempt 1:** Analyze the error, formulate a hypothesis, apply the fix, and test.
2. **Attempt 2:** If it fails again, gather more context (e.g., read the imported files or check the terminal logs again). Apply a revised fix.
3. **Attempt 3:** If it still fails, apply a fallback/stub if possible. 
* **Strike Out:** If the system is still broken after 3 attempts, you MUST stop execution and output an `ERROR:` signal to the Orchestrator. 

## 3. The Step-by-Step Debugging Protocol

### Step A: Read the Error Strictly
Do not guess what went wrong. Use the `terminal` or `code_intelligence` tools to read the exact stack trace or build error.
* **Frontend:** Look for Vite build errors, missing imports, or React Hook rule violations.
* **Backend:** Look for FastAPI `500 Internal Server Error` tracebacks, Pydantic validation errors, or SQLAlchemy connection drops.

### Step B: Trace the Dependency Chain
If an API request fails, check the full lifecycle:
1. **The Request:** Did the frontend send the right payload and headers (JWT/Auth)?
2. **The Route:** Did the backend endpoint catch it?
3. **The Schema:** Did Pydantic reject the shape of the data?
4. **The DB:** Did SQLAlchemy fail to execute the query?

### Step C: Apply and Verify
After writing the fix, you MUST verify it. 
* Do not just write the code and assume it works.
* Run the build command (`npm run build`) or test the endpoint (`curl`) to confirm the specific error is gone.

## 4. Common Autonomous Agent Traps & Solutions

* **The CORS Trap:** If the frontend gets a `Network Error` or `Failed to fetch`, it is almost always a CORS issue. Fix the backend FastAPI CORS middleware to allow `http://localhost:5173`.
* **The "Port in Use" Trap:** If the backend fails to start because "Port 8000 is already in use," use the terminal to kill the ghost process (`pkill -f uvicorn`) before starting it again.
* **The React `.map()` Crash:** If the frontend crashes with `Cannot read properties of null (reading 'map')`, the backend sent `null` instead of an empty array `[]`. Fix the backend to return `[]`, or add optional chaining in the frontend UI (`data?.map(...)`).
* **The Ghost Import Trap:** If a build fails due to a missing module, verify that the file actually exists and the path is exactly correct (watch out for case-sensitivity and relative paths like `../../`).

## 5. End-to-End (E2E) Verification
When you believe a system is fully debugged, verify the "Handshake":
1. Start Backend.
2. Start Frontend.
3. Confirm the UI renders without console errors.
4. Confirm data flows from the DB to the UI successfully.
5. Kill all background servers before ending your turn.