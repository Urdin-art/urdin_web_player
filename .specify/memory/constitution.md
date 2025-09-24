<!--
Sync Impact Report:
- Version change: 0.0.0 → 1.0.0
- List of modified principles: N/A (Initial creation)
- Added sections: Core Principles, Backend and Data Management, Governance
- Removed sections: N/A
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: None
-->
# Urdin Web Player Constitution

## Core Principles

### I. Modular and Configurable Architecture
The application is built around a core player with features and UI components that are highly configurable through external JSON files. This allows for easy customization of appearance and functionality. Configuration via URL parameters MUST override settings from loaded files.

### II. Rich User Experience
The application MUST provide a modern, visually appealing, and interactive experience. This includes responsive design for both mobile and desktop, animated album art, advanced player controls (autoplay, repeat, shuffle), PWA support for offline use, and a highly customizable theme engine. A loading spinner MUST be shown during initial application load.

### III. Data-Driven Content
All content, from song metadata to UI layout and theming, MUST be managed through structured data files (JSON). A single master song list (`master.json`) will serve as the single source of truth for all song metadata, with playlists referencing song IDs. This separates content from presentation and facilitates easier updates.

### IV. Robustness and Graceful Degradation
The application MUST be resilient. It will handle missing resources (e.g., song files, album art) by hiding the affected content without crashing or alerting the user. If the backend database connection fails, features relying on it (e.g., statistics) MUST be disabled gracefully, with an indicator shown in the backend administration panel.

### V. Comprehensive Backend Management
A secure, credential-protected backend MUST provide a user-friendly interface for managing all aspects of the application's content, configuration, and analytics. This includes visual editors for all JSON files, song and asset management, and a dashboard for viewing statistics.

## Backend and Data Management

- **Credentials**: Database and backend login credentials MUST be stored in and loaded from an `.env` file.
- **Statistics**: A backend database WILL be used to log statistics like visits, referrers, and song interactions. This feature can be disabled via the global configuration file.
- **Persistence**: User-specific data (custom playlists, preferences, etc.) MUST be stored in `localStorage`. The `localStorage` instance name is configurable per configuration file.
- **File Structure**: A master JSON file will contain all song metadata. Playlist files will only contain arrays of song IDs.

## Governance

- **Supremacy**: This Constitution supersedes all other practices and documents.
- **Amendments**: Amendments to this constitution require documentation, review, and a clear migration plan for any affected components.
- **Compliance**: All code reviews and feature implementations must verify compliance with these principles.

**Version**: 1.0.0 | **Ratified**: 2025-09-24 | **Last Amended**: 2025-09-24
