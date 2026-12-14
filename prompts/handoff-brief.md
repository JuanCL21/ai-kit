Direct handoff export request (Exception — structured technical output allowed, zero greetings, zero prose filler).



Generate a compact \*\*Brownfield Context Handoff Brief\*\* of the current project so a separate Systems Integration session can design and plug in a new module without breaking existing functionality.



\# STRICT RULES

\- Inspect the actual project files/tree on disk if tools are available; DO NOT guess or invent details. Mark anything unverifiable as `UNKNOWN`.

\- NEVER dump full source files or long logs. Keep the entire brief under \~900 tokens using terse bullet points and compact code signatures only.



\# REQUIRED SECTIONS

1\. \*\*Runtime \& Stack:\*\* Target OS, language/runtime version, dependency manager, and core installed dependencies (names + purpose in 1 line, extracted from manifest).

2\. \*\*Filtered Directory \& Module Map:\*\* Clean tree (max depth 3; exclude `.venv`, `node\\\_modules`, `.git`, caches, builds) with a 5–10 word responsibility note next to each key file/folder.

3\. \*\*Execution, Concurrency \& UI Boundary:\*\* Main entrypoint, threading/asyncio/process model, and exact mechanism connecting the core/backend to the UI (e.g., WebSockets, IPC, Qt signals, local HTTP, shared queue).

4\. \*\*Active Engines \& I/O Pipelines:\*\* Currently active AI/LLM/voice/media/browser engines, how audio/video/device I/O is captured and played (if applicable), and any known latency or blocking bottlenecks.

5\. \*\*Tool / Module Extension Contract:\*\* Exact pattern currently used to register a new tool, command, routine, or background worker. Include ONLY the minimal interface/decorator/function signature (max 10 lines).

6\. \*\*Configuration, State \& Secrets:\*\* Where settings, `.env` variables, local databases, and persistent sessions/profiles live and how they are loaded.

7\. \*\*Do-Not-Break Zones (Hard Constraints):\*\* Specific files, loops, or UI regions that new integrations MUST NOT block or modify.

