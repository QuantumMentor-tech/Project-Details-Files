# KhataDesk Project Details

- **Project ID:** `khatadesk`
- **Project Name:** KhataDesk
- **Project Type:** Desktop App
- **Project Category / Purpose:** Finance / Digital Khata
- **Status:** Will Be Working
- **Featured:** No
- **Languages:** JavaScript — 60%, HTML — 15%, CSS — 10%, SQL — 15%
- **Version:** 1.0.0
- **Last Updated Date:** 2026-10-02
- **Created Year:** 2026

## Short Description

A private, offline-first Windows desktop digital khata for managing customers, credit, payments, cash movements, passbooks, exports, and secure local backups.

## Long Description

KhataDesk is a Windows-first local-first financial desktop application designed for freelancers, shopkeepers, and small businesses that need a simple private digital khata without unnecessary cloud dependency, advertising, or complicated accounting workflows. Built with Electron, React, Node.js, and SQLite, the application uses a secure architecture where the React renderer communicates through a minimal preload/contextBridge and validated IPC layer with the Electron main process, which owns the SQLite database and financial domain logic. The product centers on a searchable customer list, customer passbooks, Give Credit and Receive Cash workflows, general Cash In and Cash Out events, dashboard summaries, date-based transaction filtering, PDF and CSV statements, backup and restore, financial integrity controls, Electron security hardening, automated testing, Windows packaging, and release verification. Financial state is derived from immutable ledger events using integer minor units, deterministic chronological ordering, and historical validation for backdated transactions.

## Purpose of this Project

KhataDesk was built to provide a straightforward private digital replacement for a traditional khata, helping users track customer receivables and business cash accurately without requiring a complex accounting platform. The project focuses on local ownership of financial data, simple daily workflows, reliable calculations, and safe backup and recovery.

## Logo Asset Path

`assets/icons/khata-desk-logo.png`

## Screenshot Previews

`assets/screenshots/dashboard.png, assets/screenshots/customer-passbook.png`

## Tags / Hashtags

`finance, khata, bookkeeping, desktop, offline, sqlite`

## Current Features

> The items below describe the project's defined core feature set and roadmap scope. Actual implementation status must be verified against the source repository before describing individual features as production-complete.

* Customer management with creation, editing, archiving, restoration, and protected deletion rules
* Customer search and navigation with a searchable customer list and passbook experience
* Give Credit and Receive Cash financial workflows with authoritative ledger updates
* Cash In and Cash Out general cash events with historical cash validation
* Customer passbook with chronological transaction history, running balances, and date-range filtering
* Dashboard with current receivable, current cash, and period financial summaries
* Keyboard-first workflows, modal handling, notifications, validation feedback, and accessibility improvements
* Customer statement PDF export with opening balance, running balance, and ending balance semantics
* CSV statement export with safe escaping and formula-injection protection
* Local SQLite backup and restore with integrity, schema, and financial validation
* Electron security hardening, validated IPC, restricted renderer privileges, and controlled navigation
* Financial integrity and recovery controls for atomic writes, backdated validation, and unknown write outcomes
* Automated unit, domain, integration, E2E, regression, and edge-case testing
* Windows packaging and installer workflow for the v1.0.0 target release

## Future Features

* WhatsApp / SMS customer communication and reminder workflows
* Expanded multi-currency and localization support without silent currency conversion
* Advanced financial reporting and analytics
* Additional productivity and business-management tools
* Potential future synchronization or multi-device capabilities, subject to a separate architecture decision
* Future accounting enhancements if the project later expands beyond the current digital-khata scope

## How to Use / Installation Guide

1. **Review the project archive:** Read `AGENT_HANDOFF.md`, `PROJECT_PROFILE.md`, `ENGINEERING_RULES.md`, and `FINANCIAL_MODEL.md` before modifying the project.
2. **Inspect the repository:** Confirm the actual source structure, implemented roadmap steps, package manager, Electron configuration, React application, SQLite schema/migrations, and existing test status.
3. **Install dependencies:** Use the project's locked package manager workflow and the dependency versions defined by the repository.
4. **Run the development build:** Start the Electron + React application through the repository's documented development command.
5. **Initialize/verify SQLite:** Confirm the application creates or opens its database through the Electron main process and applies the correct migrations.
6. **Verify core workflows:** Test customer creation/search, Give Credit, Receive Cash, Cash In, Cash Out, passbook, dashboard, exports, and backup/restore using synthetic test data.
7. **Run the test suite:** Execute unit, domain, database integration, E2E, and regression tests according to the repository documentation.
8. **Build the Windows package:** Use the documented production packaging command to generate the installer.
9. **Install the packaged application:** Test the installer on a controlled Windows environment without relying on development dependencies.
10. **Verify upgrade/data safety:** Confirm user data survives supported upgrades, uninstall/reinstall behavior follows the documented policy, and financial data is never silently recreated or deleted.
11. **Release process:** Only after the final acceptance gates pass should the project proceed to the controlled v1.0.0 release procedure.

## Technical Architecture

```text
React Renderer
      ↓
Preload / contextBridge
      ↓
Validated IPC
      ↓
Electron Main Process
      ↓
Domain / Service Layer
      ↓
Repository Layer
      ↓
SQLite
```

## Financial Model

```text
credit_given:
    customer receivable +
    cash 0

customer_payment:
    customer receivable -
    cash +

cash_in:
    customer receivable 0
    cash +

cash_out:
    customer receivable 0
    cash -
```

Money is represented as positive integer minor units.

Authoritative calculations:

```text
Customer Receivable
= sum(credit_given) - sum(customer_payment)

Current Cash
= sum(customer_payment) + sum(cash_in) - sum(cash_out)
```

Financial transaction ordering:

```text
occurred_at → created_at → id
```

## Important Scope Boundaries

KhataDesk v1.0.0 does not include:

* Cloud-first financial storage
* Mandatory online connectivity for core financial workflows
* Double-entry accounting
* Profit and loss accounting
* Balance sheet accounting
* Inventory accounting
* Tax engine
* Forecasting
* AI/LLM/SLM financial advice
* Silent currency conversion

## Roadmap

30-step roadmap covering:

1. Project Initialization & Engineering Standards
2. Electron + React Application Architecture
3. Core UI Shell & Design System
4. SQLite Database Foundation
5. Customers Data Model
6. Ledger & Cash Data Model
7. Customer List & Customer Creation
8. Customer Editing, Archiving & Deletion
9. Customer Search & Navigation
10. Give Credit Workflow
11. Receive Cash Workflow
12. Cash In / Cash Out & General Ledger Events
13. Customer Passbook Experience
14. Transaction Filtering & Date Range
15. Dashboard & Financial Summary
16. Keyboard-First Workflow
17. Modal, Notification & Feedback System
18. UX & Accessibility Polish
19. Customer Statement PDF Export
20. CSV Export & Structured Data Export
21. Backup & Restore System
22. Electron Security Hardening
23. Financial Integrity & Error Recovery
24. Performance & Reliability Optimization
25. Unit & Domain Logic Testing
26. Integration / E2E Testing
27. QA & Regression / Edge-Case Testing
28. Windows Packaging & Installer
29. Production Security, Release Audit & Documentation
30. Final Acceptance, Release Candidate & v1.0.0 Release
