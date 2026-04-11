---
name: frontend-architecture
description: Senior Frontend protocol for UI/UX development, state management, and API integration resilience. Use when building React components, styling with Tailwind, or wiring the UI to the backend.
allowed-tools:
  - read
  - write
  - terminal
---

# Skill: Frontend Development Standards & UI Resilience

## 1. UI/UX Architecture
All frontend applications must follow a component-based, mobile-first architecture.
* **Component Modularity:**
    * `src/components/`: Reusable, atomic UI elements (Buttons, Cards, Modals, Inputs).
    * `src/pages/`: Layout-heavy views that handle data fetching, state coordination, and routing.
* **Styling:** Use **Tailwind CSS** for all styling. Maintain theme consistency using `tailwind.config.js` for brand-specific tokens (e.g., "La Stepls" green).
* **Icons:** Use `lucide-react` for a modern, consistent, and lightweight iconography set.

## 2. API Integration Resilience
The frontend must never assume the backend is "instant" or "perfect."
* **Loading States:** Every asynchronous action (fetch, post, delete) MUST trigger a visual loading indicator (e.g., a spinner, skeleton screen, or disabled button state).
* **Error Handshaking:** Use `try/catch` blocks for all API calls. On error, display a user-friendly message (toast or alert) rather than a generic console error.
* **The Envelope Logic:** Always parse responses according to the **api_design_standards**: `response.data.data`.
* **Environment Config:** Use Vite's `import.meta.env.VITE_API_URL` for the backend base path. Never hardcode local URLs.

## 3. State & Data Flow
* **Local State:** Use `useState` and `useMemo` for component-level logic.
* **Global State:** For cross-component data (e.g., "La Stepls" shopping cart, user authentication), use the **React Context API** or a lightweight store like **Zustand**. 
* **Prop-Drilling:** Avoid passing props more than three levels deep; use Context for global themes or user data.

## 4. Performance & Best Practices
* **Asset Optimization:** Use Vite's built-in optimizations. Ensure all images have `alt` tags and proper aspect ratios to prevent Layout Shift.
* **Responsiveness:** Use Tailwind's mobile-first breakpoints (`sm:`, `md:`, `lg:`) to ensure the grocery store works perfectly on smartphones and desktops.
* **Clean Code:** Remove all `console.log` statements and unused imports before signaling completion.

---
**Constraint:** Do not mock data if the `api_contract.md` exists. Always attempt to connect to the real backend service. If the backend is unavailable, report the specific network error to the Master Orchestrator rather than proceeding with static mocks.