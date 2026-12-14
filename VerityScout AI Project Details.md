# VerityScout AI Project Details

## Project ID
`verityscout-ai`

## Project Name
VerityScout AI

## Project Type
AI Tool / Website

## Project Category / Purpose
AI Research

## Status
Will Be Working

> **Status note:** The 60-step roadmap and implementation prompts have been prepared. The application itself has not been verified as implemented, so this status reflects planned development rather than a claim that the software is complete.

## Featured
No

## Languages
**Actual language distribution:** Not yet established. Percentages should be measured from the implemented repository once the application code exists and has been audited.

**Proposed technologies under consideration, not yet confirmed as the final stack:**
- TypeScript / JavaScript for the web interface and application services.
- React and possibly Next.js for the user interface and web application framework.
- Node.js with TypeScript for API services and persistent background workers.
- SQL for a relational data store, with PostgreSQL or a managed option such as Supabase considered as candidates.
- CSS for styling.
- A persistent queue and worker system may be considered for asynchronous research and schedules.

No percentage split is listed yet because there is no verified codebase from which to calculate it.

## Version


## Last Updated Date
2026-10-12

## Created Year
2026

## Short Description
An AI-assisted research and product-discovery platform that compares findings across sources and presents evidence-linked results with clear uncertainty and conflict indicators.

## Long Description
VerityScout AI is a planned research and product-discovery web application designed to help users investigate questions, compare products or other candidates against stated requirements, and review the evidence behind the results. The intended workflow gathers information from permitted sources, extracts and normalizes claims and attributes, evaluates candidates against user-defined constraints, and distinguishes exact matches from near matches. Results are intended to include source links, evidence summaries, and explicit indicators for missing, stale, conflicting, or uncertain information rather than presenting every finding as verified fact. The planned platform also includes configurable AI-provider and model routing, persistent research history, scheduled research, change detection, export history, and in-app alerts. Research and extraction integrations, model providers, storage choices, and queue technologies remain subject to repository review, feasibility testing, security evaluation, and final implementation decisions.

## Purpose of this Project
VerityScout AI is intended to reduce the time and effort involved in researching options across multiple sources while making it easier to inspect why a result was selected. It aims to improve transparency by linking findings to evidence and clearly communicating uncertainty instead of promising perfect accuracy.

## Logo Asset Path


## Screenshot Previews


## Tags / Hashtags
AI research, product discovery, evidence analysis, web research, comparison, automation

## Current Features
**No end-user application features have yet been confirmed as implemented.** The following project-planning deliverables have been prepared:

- A structured 60-step implementation roadmap organized into 12 phases.
- Step-by-step coding-agent prompts covering application foundations, research workflows, providers, storage, evidence presentation, and asynchronous processing.
- A planned testing approach covering unit tests, provider contracts, integration tests, browser end-to-end tests, research-quality evaluation, and security/privacy checks.
- A release-readiness plan covering accessibility, performance, staging, deployment preparation, backups, documentation, privacy, licensing, and rollback verification.

These are planning assets, not evidence that the corresponding application features or tests already exist in a repository.

## Future Features
- Multi-source research gathering and evidence-linked extraction, subject to source permissions and provider capabilities.
- Candidate normalization, attribute comparison, and classification of exact matches, near matches, conflicts, and insufficient-evidence cases.
- AI-provider and model selection/routing with secure server-side secret management.
- Persistent research runs, searchable research history, and source-backed reports.
- Scheduled research with persistent server-side execution and status tracking.
- Change detection that compares compatible completed runs and distinguishes genuine changes from missing or inconclusive observations.
- JSON, CSV, and Markdown exports with safe output handling and provenance preservation.
- In-app alerts for meaningful research changes, with links to the underlying comparison and evidence.
- Responsive, accessible user interface and measured performance improvements.
- Automated unit, integration, and end-to-end testing, plus repeatable research-quality benchmarks.
- Secure deployment, backups, documented recovery procedures, privacy disclosures, and dependency/license records.

## How to Use / Installation Guide
**Development setup guide:** Exact commands and environment requirements must be finalized after the technology stack and repository structure are selected. Do not treat this as an installation guide for an already released application.

1. **Prepare the project workspace.** Create or open the VerityScout AI repository in the intended development environment. Inspect the existing files, package manifests, Git status, architecture, and available scripts before making changes.
2. **Confirm the architecture and prerequisites.** Select and document the final frontend, API, database, background-worker, queue, research-provider, and AI-provider choices based on requirements and tested feasibility. Record supported runtime and package-manager versions in the repository documentation.
3. **Configure environment variables securely.** Use a documented example environment file containing placeholder names only. Keep real API keys, database credentials, encryption keys, and other secrets out of source control, browser storage, client bundles, logs, and screenshots.
4. **Install dependencies using the repository's documented package manager.** Follow the lockfile and existing project scripts. Do not invent install commands before confirming the actual framework and package manager.
5. **Configure the development database and background services.** Apply approved migrations in a local or isolated development environment. Set up persistent workers and scheduling infrastructure if these capabilities are implemented; browser timers alone must not be used as a substitute for durable scheduled execution.
6. **Start the application using its verified development scripts.** Follow the README and package scripts created for the selected stack. Confirm that the interface, API, storage, and worker health checks operate as intended.
7. **Run the quality and safety checks.** Execute the documented lint, type-check, unit, integration, end-to-end, security, and research-quality tests that are actually configured. Use deterministic mocks or approved test providers for tests that should not make paid or uncontrolled external requests.
8. **Validate a complete research workflow.** Submit a test research request, inspect source-linked evidence and uncertainty indicators, check match classifications, verify history and exports, and test scheduled execution and change detection when those features are implemented.
9. **Use staging before any production release.** Verify configuration, migrations, access controls, monitoring, backups, recovery procedures, and rollback steps in staging. Do not deploy to production without explicit release authorization.

## Implementation and Accuracy Notes
- The 60-step roadmap is complete as a planning artifact; this does not establish that all steps have been executed.
- Product capabilities described as planned must not be advertised as available until implementation and acceptance tests verify them.
- Do not claim perfect research accuracy. Preserve unknown, stale, conflicting, and insufficient-evidence states in results.
- Respect website access restrictions and source terms. Do not bypass access controls or restrictions.
- Store provider credentials and other secrets only in an appropriately protected server-side mechanism; never expose them in client-side code or local storage.
- Persistent schedules and notifications require durable server-side infrastructure and observability if they are part of the released product.
- Fill in the version, logo path, screenshot paths, final stack, and language percentages after the actual repository and assets have been created and verified.
