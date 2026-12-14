- Project ID:
  mediavault-downloader

- Project Name:
  MediaVault Downloader

- Project Type:
  Desktop App

-Project Category / Purpose:
  Media Tools

-Status:
  Working

-Featured:
  Yes

-Version:
  1.0.0

-Last Updated Date:
  2026-06-26

-Created Year:
  2026

-Short Description:
  MediaVault Downloader is a professional Windows desktop app for authorized media downloads, local media conversion, audio extraction, video compression, and media task management.

-Long Description:
  MediaVault Downloader is a modern C# WPF desktop application designed to help users manage authorized media downloads and process local media files in one secure, professional workspace. The app includes a dark premium UI, download queue system, URL validation engine, provider-based platform structure, SQLite database storage, FFmpeg integration, audio extraction tools, video conversion tools, video compression tools, history tracking, settings management, logging, error handling, compliance rules, installer packaging, auto-update preparation, and release-ready QA structure. The app is designed with strict safety and permission rules, meaning it only supports content the user owns, created, or has permission to download or process.

-Purpose of this Project:
  This project was built to create a safe and professional media utility that helps users organize authorized downloads and process local video/audio files without depending on multiple separate tools. It solves the problem of scattered media workflows by combining queue management, conversion, compression, history, settings, and compliance protection inside one desktop app.

-Logo Asset Path:
  assets/icons/mediavault-downloader-logo.png

-Screenshot Previews:
  assets/screenshots/mediavault-downloader-dashboard.png, assets/screenshots/mediavault-downloader-downloads.png, assets/screenshots/mediavault-downloader-converter.png

-Tags / Hashtags:
  media, downloader, converter, ffmpeg, desktop-app, productivity

-Current Features:
* Professional C# WPF desktop app architecture with MVVM structure
* Modern dark theme UI with custom title bar, sidebar navigation, dashboard, cards, and responsive layouts
* Authorized download queue system with URL validation, platform detection, task status, progress tracking, pause/resume/cancel/retry actions, and SQLite storage
* Provider-based architecture prepared for YouTube, TikTok, Facebook, Instagram, and direct media links using safe authorized-source rules only
* Local media import system for supported video and audio formats
* FFmpeg and FFprobe integration for metadata reading and local media processing
* Audio extraction tool for converting local video files into MP3, WAV, M4A, AAC, FLAC, and OGG
* Video conversion tool for converting local videos into MP4, MOV, MKV, WEBM, and AVI
* Video compression tool with light, balanced, high-compression, and custom preset planning
* Download and processing history page with search, filters, sorting, details, open file/folder actions, delete record, clear history, and CSV export
* Complete settings page for folders, FFmpeg paths, appearance, safety, privacy, database backup/restore, logs, performance, and update preferences
* Logging system with app, error, FFmpeg, database, and activity logs stored locally
* Error handling framework with friendly user messages, developer mode, validation helpers, and safe command execution
* Compliance and permission system with first-launch usage rules, privacy notice, Safe Mode, permission checkboxes, blocked unsafe actions, and sanitized compliance logs
* Performance optimization plan with lazy loading, throttled progress updates, metadata caching, list virtualization, temp cleanup, and safe app closing
* Testing framework plan using xUnit with service, repository, helper, ViewModel, validation, compliance, database, and release QA tests
* Windows installer creation plan using Inno Setup with Start Menu shortcut, optional desktop shortcut, app icon, release documents, and AppData preservation
* Auto-update system preparation with update manifest, version checking, update download progress, SHA256 verification, and installer handoff
* Full offline backup ZIP pack containing master prompt, all 27 steps, backup files, QA checklists, release documents, logo notes, and future chat continuation file

-Future Features:
* Real authorized provider integrations using official APIs or user-authorized export sources where legally supported
* Advanced FFmpeg progress parser for more accurate conversion and compression progress
* Code-signed installer for public release and reduced Windows SmartScreen warnings
* Portable version package for users who want to run the app without a traditional installer
* Multi-language support for English, Urdu, Hindi, and other languages
* Advanced batch media processing with presets, profiles, and scheduled tasks
* Cloud backup or encrypted local backup for settings and history
* Enhanced app icon set, splash screen, and branded installer graphics
* Optional account/license integration with KeyForge Studio or the Quantum Mentor software ecosystem
* More detailed analytics dashboard for storage usage, task success rate, and media processing history

-How to Use / Installation Guide:
1. Download or unzip the MediaVault Downloader project package.
2. Open the project in Visual Studio 2022 or newer with .NET 8 installed.
3. Restore NuGet packages and make sure the WPF desktop workload is available.
4. Build the solution in Debug mode first to confirm the project compiles successfully.
5. Run the app and accept the first-launch usage rules confirming that the app will only be used for authorized media downloads and local media processing.
6. Open Settings and configure the default download folder, audio output folder, video output folder, and compression output folder.
7. Configure FFmpeg by placing ffmpeg.exe and ffprobe.exe inside the Tools/FFmpeg folder or selecting their paths from the Settings page.
8. Use the Downloads page to paste an authorized media link, validate it, confirm permission, and add it to the queue.
9. Use the Converter page to import local video/audio files from your computer and then extract audio, convert video, or compress video after confirming permission.
10. Use the History page to review completed, failed, cancelled, downloaded, converted, extracted, and compressed tasks.
11. Use the Settings page to manage logs, backups, performance settings, compliance settings, FFmpeg paths, and update preferences.
12. Before release, run the automated tests and complete the manual QA checklist.
13. Build the app in Release mode using .NET 8 and publish it for win-x64.
14. Use the Inno Setup script to create the Windows installer.
15. Install the app, test first launch, confirm shortcuts work, verify AppData storage, and make sure uninstall preserves user data.
