# CUTORYX Studio Project Details

- **Project ID:**
  `cutoryx-studio`

- **Project Name:**
  CUTORYX Studio

- **Project Type:**
  Desktop App

- **Project Category / Purpose:**
  Video Editing

- **Status:**
  Will Be Working

- **Featured:**
  No

- **Languages:**
  Provisional estimate based on the planned architecture, not a measured breakdown of an implemented repository:
  - Rust: 45%
  - TypeScript: 35%
  - CSS: 10%
  - JavaScript: 5%
  - HTML: 5%

- **Version:**
  

- **Last Updated Date:**
  2026-10-16

- **Created Year:**
  2026

- **Short Description:**
  A local-first AI-assisted desktop video editor designed to streamline media analysis, timeline editing, music placement, audio processing, and high-quality video export.

- **Long Description:**
  CUTORYX Studio is planned as a local-first desktop video editor built with Rust and Tauri, with a React, TypeScript, Vite, and Tailwind CSS interface. It is designed to combine reliable video import and preview, frame-aware timeline editing, local media analysis, optional consent-based Gemini-assisted analysis, validated segment recommendations, and a structured export pipeline powered by FFmpeg and FFprobe. Its planned music-intelligence workflow includes a local music library, licensed-model evaluation where suitable, reviewable mood tags, user overrides, event-aware music placement, fades, crossfades, volume controls, and dialogue-aware ducking. The project emphasizes non-destructive editing, local data persistence, secure credential handling, measurable export verification, and a documented cross-platform release process. These capabilities describe the defined project scope; implementation and release readiness must be confirmed against the actual repository and tests.

- **Purpose of this Project:**
  CUTORYX Studio aims to make complex video-editing workflows more approachable by combining dependable timeline and export tools with optional AI-assisted analysis and music intelligence. Its local-first design is intended to preserve user control, protect original media, and provide transparent, reviewable editing recommendations.

- **Logo Asset Path:**
  

- **Screenshot Previews:**
  

- **Tags / Hashtags:**
  video-editing, desktop-app, Rust, Tauri, FFmpeg, AI-assisted-editing

- **Current Features:**
  The following project-definition assets are established in this planning record. Product functionality itself has not been independently verified as implemented.
  - CUTORYX Studio product concept and local-first architecture defined.
  - Rust/Tauri desktop architecture and React/TypeScript/Vite/Tailwind frontend specified.
  - Detailed 33-step implementation roadmap drafted.
  - Scope includes non-destructive media handling, validated export plans, and explicit security/privacy boundaries.

- **Future Features:**
  - Implement and validate media import, preview, timeline editing, background jobs, and project persistence.
  - Implement local analysis, optional consent-based AI analysis, mood-tag review, music placement, fades, crossfades, dialogue-aware ducking, and audio-quality verification.
  - Complete golden-media regression tests, cross-platform packaging and installation checks, dependency/security/license review, performance profiling, recovery documentation, and final release-candidate acceptance.

- **How to Use / Installation Guide:**
  The application package and repository scripts have not been verified in this planning record. Use the following as a development setup outline and confirm each command against the actual repository before running it.
  1. **Prepare the development environment:** Install a compatible Rust toolchain, Node.js, the package manager specified by the repository lockfile, Git, and the platform prerequisites required by Tauri v2.
  2. **Obtain the project source:** Clone or open the CUTORYX Studio repository in the development environment, then inspect the README and repository-specific setup instructions.
  3. **Install frontend dependencies:** From the repository root, run the install command appropriate to the existing package manager and lockfile. Do not replace the package manager or create a second lockfile.
  4. **Prepare multimedia sidecars:** Obtain the approved, target-compatible FFmpeg and FFprobe binaries through the project's documented provisioning method. Verify their architecture and required codec/filter capabilities; do not rely on a globally installed binary unless the application explicitly supports that configuration.
  5. **Configure optional services:** If Gemini-assisted analysis is implemented and needed, configure credentials through the application's approved secure-storage workflow. Do not commit API keys or put them in frontend source files.
  6. **Run the application in development mode:** Use the development command documented by the repository's `package.json`, Tauri configuration, and README. Confirm that the required native toolchain and sidecars are available before launch.
  7. **Validate basic workflows:** Import a lawful test media file, inspect its metadata, create or open a test project, and verify that preview/export operations available in the current implementation work as expected.
  8. **Build a distributable package:** Follow the repository's target-specific Tauri packaging instructions. Test the package in an isolated environment rather than assuming a successful build proves installation readiness.
  9. **Protect project data:** Back up project files and any application-managed databases using the documented, consistency-safe procedure before upgrading or migrating data. Do not delete application data during uninstall unless that behavior is explicit and understood.

---

**Metadata note:** Status is set to `Will Be Working` and Version, Logo Asset Path, and Screenshot Previews are left blank because no verified implementation build, versioned package, logo path, or screenshot path was provided for this record. Language percentages are provisional architecture estimates and should be replaced with measured values when the repository is available.
