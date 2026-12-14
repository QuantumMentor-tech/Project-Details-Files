# Cine Vault Project Details

## Project ID:
`cinevault`

## Project Name:
`Cine Vault`

## Project Type:
`Website`

## Project Category / Purpose:
`Movie Streaming`

## Status:
`Will Be Working`

## Featured:
`No`

## Languages:
- JavaScript / JSX: **65%**
- CSS: **20%**
- HTML: **10%**
- SQL: **5%**

## Version:
`0.1.0`

## Last Updated Date:
`2026-10-01`

## Created Year:
`2026`

## Short Description:
A modern movie discovery and authorized streaming platform with search, watch history, continue-watching, watchlists, user accounts, and permitted playback/download options.

## Long Description:
Cine Vault is planned as a modern, responsive movie discovery and streaming website focused on searchable movie metadata, detailed movie pages, authorized video playback, user accounts, watchlists, watch history, continue-watching, permitted downloads, source and rights information, reporting, administration, advanced search, recommendations, and operational monitoring. The technical architecture uses React for the frontend, Node.js with Express for the backend/API layer, and MySQL for persistent application data. The platform separates movie metadata, rights and source information, playback, and user state so that future sections such as Anime, Donghua, and TV can be added without rebuilding the core architecture. Media must come only from authorized, public-domain, licensed, creator-authorized, first-party authorized, or otherwise permitted sources.

## Purpose of this Project:
The project is designed to provide a clean, fast, easy-to-navigate platform for discovering and watching legally available movies while preserving personal viewing state such as watchlists, history, and resume progress. It also establishes a reusable technical foundation that can later expand into additional media categories without replacing the core user, rights, source, and playback architecture.

## Logo Asset Path:
`assets/icons/cinevault-logo.png`

## Screenshot Previews:
`assets/screenshots/preview1.png`
`assets/screenshots/preview2.png`

## Tags / Hashtags:
`movies, streaming, watchlist, continue-watching, cinema, entertainment`

## Current Features:
> The project specification defines the following as the MVP/current feature set. These items describe the approved product scope; implementation status should be verified against the actual repository before treating any item as production-built.

* Responsive movie-focused homepage with featured content and categorized rows.
* Movie search with title-based search, autocomplete, and filtering.
* Movie detail pages with poster, backdrop, synopsis, genres, release information, runtime, ratings, and source information.
* Authorized streaming player for permitted video sources.
* Quality and source selection where the authorized provider supports multiple streams.
* Continue Watching with saved playback position.
* Watch History showing previously watched movies.
* Bookmark / Watchlist system for saving movies.
* User registration and login.
* User profile and personal library.
* Movie categories such as Trending, Popular, Recently Added, New Releases, Genres, and Free-to-Watch.
* Permitted Download functionality that appears only when the underlying source explicitly allows downloading.
* Mobile, tablet, and desktop responsive design.
* Search suggestions/autocomplete.
* Related and recommended movie sections.
* Basic content and broken-source reporting.
* Admin-controlled movie and content management.
* Source and license metadata associated with playable content.
* Basic security controls for users, administration, API access, and protected resources.

## Future Features:
* Anime section.
* Donghua section.
* TV Shows / Series section.
* Multi-language interface.
* Multiple subtitle and audio tracks where legally available.
* Advanced recommendation engine.
* Advanced genre, year, country, language, runtime, rating, and availability filters.
* Multiple profiles per account.
* Social watchlists.
* User ratings and reviews.
* PWA / installable web-app experience.
* Offline-friendly UI for permitted downloadable content.
* Watch-party / synchronized viewing.
* Notifications for newly added titles.
* Advanced movie request and moderation workflows.
* Automated source health checks and content-health monitoring.
* CDN integration for first-party authorized media.
* Multi-region content availability.
* Advanced analytics dashboards.
* Subscription/supporter tier if the business model later requires it.
* Advertisement management if advertising is introduced.
* API layer for future mobile or desktop clients.

## How to Use / Installation Guide:
1. Install a current supported Node.js release.
2. Install MySQL and create a dedicated Cine Vault database.
3. Create or clone the project repository with separate `frontend/`, `backend/`, `database/`, `docs/`, and `assets/` areas as defined by the project architecture.
4. Install frontend and backend dependencies using the repository lockfiles and package configuration.
5. Configure environment variables for the backend, database connection, authentication/session secrets, movie metadata API configuration, and authorized media-provider configuration. Never place private secrets in frontend code or source control.
6. Create and run the MySQL schema and all required migrations.
7. Configure the TMDB integration for metadata/search/discovery only, while keeping media rights and playback authorization in Cine Vault's own source/rights layer.
8. Add only authorized, public-domain, licensed, creator-authorized, first-party authorized, or otherwise permitted media sources. A working URL alone is never sufficient proof of rights.
9. Seed or import the initial movie catalog using approved metadata and content records.
10. Start the Node.js/Express backend in the configured environment.
11. Start the React frontend development server.
12. Open the frontend in a browser and verify the application can communicate with the backend API.
13. Create a controlled test user account.
14. Test search, movie details, authentication, watchlists, watch progress, history, continue-watching, playback, permitted downloads, reporting, and protected admin functionality.
15. Run unit, integration, API, database, authorization, responsive, accessibility, provider, and end-to-end tests as applicable.
16. Perform security and production-readiness verification before any deployment.
17. For production deployment, follow the project's deployment, backup, restore, monitoring, rollback, and incident-response documentation before exposing the application to real users.

## Core Architecture:
`Movie Metadata → Rights / Source Information → Playback → User State`

## Recommended Technology Architecture:
### Frontend
- React
- JavaScript / JSX
- HTML
- CSS
- React Router
- Reusable component system
- Responsive layout

### Backend
- Node.js
- Express
- REST API
- Authentication and authorization middleware
- Validation middleware
- Rate limiting
- Secure HTTP headers
- Centralized error handling
- Logging
- Admin-only content management endpoints

### Database
- MySQL 8.4 LTS
- Core entities include users, roles, movies, genres, movie_genres, media_sources, subtitles, watch_history, watch_progress, watchlists, downloads, reports, content_requests, and audit_logs.

## Critical Content / Rights Rule:
Cine Vault must only stream, embed, link to, or offer downloads for media the project is authorized to use. TMDB and other metadata providers do not grant a license to host or redistribute copyrighted media. A source URL being reachable does not prove authorization, and a downloadable link must never be exposed merely because a download URL exists.

## Recommended Media Source Types:
- `FIRST_PARTY_AUTHORIZED`
- `PUBLIC_DOMAIN`
- `CREATOR_AUTHORIZED`
- `LICENSED_PROVIDER`
- `EXTERNAL_WATCH_LINK`

## Admin Roles:
- `USER`
- `MODERATOR`
- `EDITOR`
- `ADMIN`
- `SUPER_ADMIN`

## Core Public Routes:
- `/`
- `/movies`
- `/movies/:slug`
- `/search`
- `/genres`
- `/genre/:slug`
- `/watch/:slug`
- `/about`
- `/contact`
- `/terms`
- `/privacy`
- `/copyright`

## Core User Routes:
- `/login`
- `/register`
- `/profile`
- `/watchlist`
- `/history`
- `/continue-watching`
- `/downloads`

## Future Expansion Routes:
- `/anime`
- `/anime/:slug`
- `/donghua`
- `/donghua/:slug`
- `/tv`
- `/tv/:slug`

## Approved Development Roadmap:
The project roadmap contains **36 implementation steps** ending with:

**Step 36 — Deployment, Documentation, Backup & Production Launch**

Steps 1–36 were delivered as detailed implementation prompts in the project conversation. Step 36 is the final approved roadmap step; there is no approved Step 37.
