---
name: terminal-safety
description: Safety protocols for autonomous terminal usage, non-interactive execution, and process lifecycle management. Use whenever executing shell commands, installing packages, or managing dev servers.
allowed-tools:
  - terminal
---

# Skill: MCP Terminal Execution & Process Reliability

## 1. The Non-Interactive Protocol
You are an autonomous agent and cannot respond to interactive prompts. You MUST bypass all human-intervention requests to prevent the terminal from hanging.
* **Force Flags:** Always use `-y`, `--yes`, `--force`, or `-f` (e.g., `npm init -y`, `rm -rf`, `apt-get install -y`).
* **Defaults:** Use `npx` with `--yes` to skip the "Need to install the following packages" confirmation.
* **Environment Variables:** Where supported, use `CI=true` or `DEBIAN_FRONTEND=noninteractive` to suppress interactive prompts.

## 2. Atomic Directory Chaining
Never assume the terminal maintains your current working directory (CWD) across different turns.
* **Chaining Logic:** Always use `&&` to combine directory navigation and execution in a single command.
    * **Correct:** `cd backend && npm install && npm run build`
    * **Incorrect:** Running `cd backend`, then running `npm install` in a separate turn.
* **Path Verification:** Before executing a command, if you are uncertain of your location, run `ls` or `pwd` to confirm the folder structure.

## 3. Port & Process Lifecycle Management
Ghost processes are the primary cause of "Port already in use" errors during multi-agent handoffs.
* **The "Kill Before Start" Rule:** Before starting any server (Vite, Express, FastAPI), identify and terminate any process occupying the target port.
    * **Protocol:** `lsof -ti :3000 | xargs kill -9 || true` (or the Windows equivalent `netstat` / `taskkill` if applicable).
* **The Graceful Shutdown:** You MUST terminate development servers before ending your turn. Use `Ctrl+C` signals or process IDs (PIDs) to ensure the terminal is clear for the next agent. Do not leave "watch" modes running.

## 4. Idempotency & Verification
Ensure your commands can be run multiple times without causing a failure.
* **Idempotent Commands:** Use `mkdir -p` to avoid "File exists" errors and `npm install` (which checks existing packages) rather than destructive commands.
* **Success Detection:** Do not assume a command succeeded based on its exit code alone. After a critical step (like a database migration), use `ls` or `grep` on logs to verify the result exists on disk.
* **Error Recovery:** If a command fails due to a missing dependency, install that dependency immediately and retry the original chained command.

---
**Constraint:** Do not run servers in the background (using `&`) unless you have a robust way to track and kill the PID later. Synchronous execution followed by a stop signal is the safest path for autonomous verification.