QUANTUM MENTOR-LAB — PROJECT DETAILS ENTRY
========================================================================

- Project ID:
qmgames-store

- Project Name:
Quantum Mentor Games Store

- Project Type:
Website

-Project Category / Purpose:
Game Store

-Status:
Working

-Featured:
Yes

-Languages:
PHP 40%, HTML 20%, CSS 18%, JavaScript 12%, MySQL/SQL 10%

-Version:
1.0.0

-Last Updated Date:
2026-07-07

-Created Year:
2026

-Short Description:
A legal game discovery and download website for browsing authorized, freeware, open-source, demo, and permission-based games.

-Long Description:
Quantum Mentor Games Store, also known as QMGames Store, is a custom PHP and MySQL game discovery website built for legal and authorized game listings. The project includes public pages for browsing games, searching, viewing categories, reading game details, opening safe download confirmations, reporting broken links, and contacting the site owner. It also includes an admin area with login protection, dashboard overview, game management, download link management, and category management. The website uses PHP for dynamic pages, MySQL for stored game data, HTML for page structure, CSS for the dark/light responsive design, and JavaScript for theme switching, admin UI helpers, form improvements, and interaction polish.

-Purpose of this Project:
This project was built to create a professional, organized, and legal game download/discovery platform where gamers can find safe game information and authorized download sources in one clean place. It solves the problem of scattered game listings by giving users categories, search, game details, requirements, screenshots, reports, and admin-controlled download links.

-Logo Asset Path:
assets/icons/qmgames-logo.png

-Screenshot Previews:
assets/screenshots/qmgames-home-preview.png, assets/screenshots/qmgames-games-preview.png, assets/screenshots/qmgames-admin-preview.png

-Tags / Hashtags:
games, store, php, mysql, downloads, admin

-Current Features:
* Professional PHP + MySQL website structure for QMGames Store
* Dark/light theme system with responsive public UI
* Homepage with hero section, featured games, trending/latest games, categories, legal notice, and CTA
* Games listing page with search, filters, sorting, pagination, and active-game-only display
* Category directory and category detail pages with active category visibility
* Game detail page with cover, banner, descriptions, platform, version, size, requirements, screenshots, trailer, categories, tags, related games, and active download options
* Safe download confirmation system using internal link IDs, session token protection, active-link validation, and safe redirect rules
* Download view/click counter polish with protected redirect counting
* Broken download link report system with CSRF, honeypot, validation, and database saving
* Global search system with keyword search, filters, sorting, pagination, search suggestions, and no-results states
* Professional 404 and friendly error message system
* Contact page with contact form, CSRF protection, honeypot protection, optional cooldown, and database message storage
* About page explaining mission, legal download policy, trust, safety, and roadmap
* Privacy Policy page explaining contact data, report data, localStorage/theme preference, analytics, external links, and future features
* Disclaimer page covering legal downloads, external links, game ownership, file safety, user responsibility, no warranty, and report/removal requests
* Admin login and logout system with password_hash/password_verify, session protection, CSRF, and protected admin pages
* Admin dashboard with stat cards, recent games, recent reports, recent messages, quick actions, and website health panel
* Admin game management with add/edit/list, cover/banner upload, slugs, categories, tags, statuses, legal license types, and soft archive
* Admin download link management with add/edit/list, provider, URL validation, link type, file size, status, legal confirmation, and public visibility control
* Admin category management with add/edit/list, slug generation, duplicate slug validation, icon/symbol, status, sort order, and games count
* Final v1.0 polish plan for responsive design, SEO, robots.txt, sitemap.xml, security, performance, testing, README, and release readiness
* Offline backup and rebuild vault files created for local AI-agent use
* XAMPP viewing instructions and PHP-vs-HTML clarification documented

-Future Features:
* Advanced Admin Reports Management for reviewing, filtering, resolving, and archiving broken link reports
* Admin Contact Messages Management for reading, searching, marking, archiving, and responding to user messages
* Admin Site Settings Management for editing website name, contact placeholders, logo paths, SEO defaults, and theme settings
* Game requirements and screenshots management from the admin panel
* Dynamic sitemap generator for active games and active categories
* Backup/export system for database and project configuration
* Public user accounts with profile, saved games, favorites, and download history
* User game library and wishlist system
* Legal paid store system with secure purchases, order history, and payment integration
* Optional desktop game launcher idea with installed games list, download manager, and update checker

-How to Use / Installation Guide:
1. Install XAMPP on your Windows computer.
2. Copy the project folder into the XAMPP htdocs directory, for example: C:\xampp\htdocs\quantum-mentor-games-store
3. Open XAMPP Control Panel and start Apache and MySQL.
4. Open phpMyAdmin in the browser using: http://localhost/phpmyadmin
5. Create a database named qmgames_store.
6. Import database/database.sql into the qmgames_store database.
7. If seed.sql exists, import database/seed.sql after the main database file.
8. Open includes/config.php and confirm the local database settings are correct: DB_HOST localhost, DB_NAME qmgames_store, DB_USER root, and empty DB_PASS for default XAMPP.
9. Open the public website in the browser using: http://localhost/quantum-mentor-games-store/
10. Open the admin panel using: http://localhost/quantum-mentor-games-store/admin/login.php
11. Create or insert the first admin account using a password_hash-generated password as described in the admin setup guide.
12. Log in to the admin panel and add categories, games, legal download links, and required game information.
13. Test public pages including homepage, games, categories, game details, search, download confirmation, report link, contact, about, privacy policy, disclaimer, and 404.
14. Test admin pages including dashboard, game management, download link management, category management, login, and logout.
15. Before publishing online, update SITE_URL, use a strong admin password, enable HTTPS, review legal pages, disable public error display, protect uploads, and run the final security checklist.
========================================================================
