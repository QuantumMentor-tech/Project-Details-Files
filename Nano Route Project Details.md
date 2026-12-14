# Nano Route Project Details

- Project ID:
  `nano-route`

- Project Name:
  `Nano Route`

- Project Type:
  `Desktop App`

- Project Category / Purpose:
  `AI Orchestration`

- Status:
  `Working`

- Featured:
  `No`

- Languages:
  `Rust (45%), TypeScript/React (35%), Python/ONNX Runtime (10%), Tailwind CSS/CSS3 (10%)`

- Version:
  `1.0.0-alpha`

- Last Updated Date:
  `2026-09-30`

- Created Year:
  `2026`

- Short Description:
  `A privacy-preserving Windows desktop AI orchestrator that uses a local SLM to evaluate prompts and route them to suitable frontier LLM providers.`

- Long Description:
  `Nano Route is a Windows desktop AI orchestration application built around a local-first architecture using Tauri v2, React/TypeScript, Rust, SQLite, Windows DPAPI, and a local SLM runtime. The application evaluates user prompts locally, determines request complexity and capability requirements, and routes eligible requests to supported frontier LLM providers through a controlled provider abstraction. Its architecture is designed around privacy, secure credential storage, local persistence, request preflight, provider compatibility, budget awareness, streaming responses, history, diagnostics, recovery, and extensive reliability and security controls.`

- Purpose of this Project:
  `Nano Route was built to provide a privacy-conscious desktop layer for intelligently coordinating multiple LLM providers without requiring every routing decision to happen remotely. It aims to reduce manual provider selection while keeping sensitive configuration, credentials, and core orchestration state under local application control.`

- Logo Asset Path:
  ``

- Screenshot Previews:
  ``

- Tags / Hashtags:
  `AI orchestration, SLM routing, LLM router, Tauri, local-first, Windows desktop`

- Current Features:
  * Tauri v2 Windows desktop architecture with React/TypeScript frontend and Rust native core.
  * Local SLM-based prompt evaluation and intelligent routing architecture for supported frontier LLM providers.
  * SQLite local persistence with Windows DPAPI-protected provider credentials and explicit secret-handling boundaries.
  * Provider/model registry, capability checks, health/reachability awareness, routing policy, manual override, request preflight, context and budget guardrails.
  * Chat, streaming, history, drafts, attachments, templates/presets, conversation branching, bookmarks/notes, context collections, request inspection, active request monitoring, connectivity awareness, provider/model compatibility, privacy governance, audit trail, and global local search architecture defined across the project roadmap.
  * Local diagnostics, help, notifications, command palette, preferences, workspace profiles, session continuity, reset, import/export, integrity verification, maintenance, recovery, security auditing, and production-readiness infrastructure defined across the roadmap.

- Future Features:
  * Continue implementation, validation, integration, and production hardening of the post-roadmap capabilities defined after Step 90.
  * Further provider/model compatibility maintenance, registry drift handling, reliability improvements, and controlled release updates as provider APIs and model capabilities evolve.
  * Continued performance, security, privacy, Windows compatibility, recovery, and regression hardening based on real implementation findings.
  * Additional post-release maintenance and product improvements only after the current roadmap scope is implemented and validated.

- How to Use / Installation Guide:
  1. Install Node.js 20.x LTS or newer and ensure the required Windows Rust/Tauri development environment is available.
  2. Install Rust Stable with the `x86_64-pc-windows-msvc` target, plus Visual Studio 2022 or Build Tools with the C++ Desktop workload and WebView2 on Windows.
  3. Open the Nano Route project in VS Code or the project's supported development environment, then run `npm install`.
  4. Run `npm run setup:models` to prepare the local SLM/model assets required by the project.
  5. Start the desktop application in development mode with `npm run tauri dev`.
  6. Configure supported provider credentials through Nano Route's secure provider-management UI. Credentials must remain inside the application's protected native credential mechanism and must not be placed in frontend localStorage or plaintext files.
  7. Use the chat composer to enter a request. The request should pass through the existing context, budget, compatibility, and routing pipeline before provider execution.
  8. For a production Windows build, run `npm run tauri build` and validate the generated `.exe` and `.msix` artifacts using the project's release, security, compatibility, and QA procedures.
