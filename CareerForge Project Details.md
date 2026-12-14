# CareerForge Project Details

- Project ID:
  career-forge

- Project Name:
  CareerForge

- Project Type:
  Desktop App

- Project Category / Purpose:
  Resume & CV

- Status:
  Working

- Featured:
  Yes

- Languages:
  TypeScript — 40%
  Rust — 30%
  CSS / Tailwind CSS — 15%
  SQL / SQLite — 10%
  HTML — 5%

- Version:
  1.0.0-alpha

- Last Updated Date:
  2026-10-05

- Created Year:
  2026

- Short Description:
  A privacy-first Windows desktop resume and CV workspace for creating, tailoring, analyzing, and exporting professional career documents entirely with local-first workflows.

- Long Description:
  CareerForge is a privacy-first Windows desktop application designed as a complete resume and CV creation workspace. Built around a Tauri v2 desktop shell with React and TypeScript on the frontend, Rust for the native application layer, and SQLite for local persistence, it combines guided resume creation with an advanced blank-canvas editing experience. The application supports structured resume editing, customizable sections, professional templates, multi-page document rendering, PDF and DOCX export, JSON and TXT portability, local ATS analysis, keyword and content diagnostics, targeted resume versions, revision history, backups and crash recovery, accessibility features, performance optimizations, and optional provider-agnostic AI assistance. The architecture is local-first and offline-capable, with privacy and controlled data access treated as core product requirements.

- Purpose of this Project:
  CareerForge was built to provide a professional resume-building workspace without requiring a cloud account or mandatory online service. It solves the problem of managing resume creation, customization, ATS preparation, versions, and exports in one privacy-focused Windows application while keeping core documents and user data under local control.

- Logo Asset Path:
  assets/icons/careerforge-logo.png

- Screenshot Previews:
  assets/screenshots/preview1.png, assets/screenshots/preview2.png, assets/screenshots/preview3.png

- Tags / Hashtags:
  resume, cv, career, ats, desktop, productivity

- Current Features:
  * Guided structured resume editing with personal information, summary, work experience, education, skills, and project data
  * Advanced blank-canvas editor with drag-and-drop section and block reordering
  * Modular custom resume blocks, including free text, multi-column bullet lists, key metrics, and skill grids
  * A4 and Letter document geometry with zoom, page-break detection, overflow analysis, typography, spacing, and layout controls
  * Professional template registry and template library with eight production template IDs
  * Multi-page document preview and high-fidelity PDF and DOCX export
  * JSON Resume import/export and plain-text export
  * Centralized export management and export history
  * Local ATS parseability analysis, keyword and skill matching, formatting diagnostics, action-verb and content-quality analysis, and explainable ATS reporting
  * Application settings, revision history, targeted resume versions, candidate/job targeting, autosave, crash recovery, backup, restore, and portable project packages
  * Provider-agnostic optional AI architecture supporting local AI and BYOK provider workflows with protected credentials

- Future Features:
  * Further production hardening and Windows release improvements based on post-release QA findings
  * Additional resume templates and advanced document customization options
  * Expanded career-targeting and job-specific resume workflows
  * Additional optional local AI capabilities while preserving privacy and user-controlled generation
  * Continued export compatibility, accessibility, performance, and regression improvements

- How to Use / Installation Guide:
  1. Open the CareerForge project in the supported Windows development environment and install the project's declared frontend and Rust/Tauri dependencies using the repository's documented setup commands.
  2. Start the application in development mode to verify the React, TypeScript, Rust, Tauri, and SQLite layers are initialized correctly.
  3. Launch CareerForge and create a new resume, then enter personal information, summary, experience, education, skills, and other supported sections.
  4. Choose a professional template or use the blank-canvas editor to arrange resume sections and custom blocks.
  5. Configure document settings such as page size, typography, spacing, and layout, then review the multi-page preview and overflow diagnostics.
  6. Run the local ATS analyzer and content diagnostics to review parseability, keywords, skills, formatting, and content quality.
  7. Create targeted resume versions when tailoring documents for specific roles, while preserving the original resume as an independent source document.
  8. Export the finished resume to PDF, DOCX, JSON, or TXT as needed and review the generated files.
  9. Use revision history, autosave, backup, and restore features to protect and recover local work.
  10. For a production Windows release, use the repository's release and packaging workflow to build, sign, validate, and install the final CareerForge release candidate.

> Note: The language percentages are planning-level estimates based on the current architecture and are not a measured lines-of-code breakdown.
