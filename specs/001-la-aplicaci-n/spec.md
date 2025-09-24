# Feature Specification: Urdin Web Player

**Feature Branch**: `001-la-aplicaci-n`  
**Created**: 2025-09-24 
**Status**: Draft  
**Input**: User description: "Vamos a desarrollar una aplicación web para reproducir listas de reproducción de canciones en mp3..."

## Clarifications

### Session 2025-09-24
- Q: To ensure the design handles the expected load, how many songs and concurrent users should the application support?  → A: Up to 100 songs and 50 concurrent users.
- Q: Regarding security, what is the most important aspect to protect? → A: Preventing unauthorized changes to playlist content.
- Q: Should there be different user roles with different permissions in the backend? → A: No, a single administrator role is sufficient.
- Q: What is an acceptable song load time for a user on a standard broadband connection? → A: Performance is not a critical concern.
- Q: How should the application behave when a playlist is empty or fails to load? → A: Do nothing, just show an empty playlist.

## User Scenarios & Testing

### Primary User Story
As a user, I want to listen to music playlists through a beautiful and modern web application. I want to be able to customize my experience, save my favorite songs, and even use the app offline.

### Acceptance Scenarios
1.  **Given** a user visits the web application for the first time, **When** the page loads, **Then** a modal with terms and conditions is displayed.
2.  **Given** a user has accepted the terms, **When** they select a playlist, **Then** the songs in that playlist are displayed and the first song starts playing automatically.
3.  **Given** a song is playing, **When** the user clicks the "shuffle" button, **Then** the playlist order is randomized.
4.  **Given** a user has marked songs as favorites, **When** they click on "Mi Lista", **Then** a playlist with their favorite songs is displayed.
5.  **Given** a user is on a mobile device, **When** they put the app in the background, **Then** they can control the music from the notification shade.
6.  **Given** a user has downloaded a song, **When** they are offline, **Then** they can still play the downloaded song.

### Edge Cases
- What happens when a song's audio file is missing? The song should be removed from the list without alerting the user, but an alert should be visible in the backend.
- How does the system handle a database connection failure? The app should continue to function, but statistics and other DB-dependent features will be disabled gracefully.
- What happens if a user tries to load a non-existent configuration file via the URL? The application should load the `default.json` configuration.
- What happens if a playlist is empty or fails to load? The application should display an empty playlist area without any specific message.

## Requirements

### Functional Requirements
- **FR-001**: The system MUST be a web application for playing mp3 playlists.
- **FR-002**: The system MUST support static (JPG) and animated (MP4) album art.
- **FR-003**: The system MUST display subtitles from VTT files with HTML rendering.
- **FR-004**: The system MUST allow loading playlists from external JSON files.
- **FR-005**: Users MUST be able to create a personal "Mi Lista" of favorite songs.
- **FR-006**: The system MUST provide player controls: autoplay, repeat, shuffle, mute, volume, and a seek bar.
- **FR-007**: The UI MUST be responsive and adapt to both mobile and desktop screens.
- **FR-008**: The application's appearance and content MUST be configurable via JSON files.
- **FR-009**: The system MUST be installable as a Progressive Web App (PWA).
- **FR-010**: The PWA MUST support offline playback of cached songs.
- **FR-011**: The system MUST have a backend for managing content, configuration, and statistics.
- **FR-012**: The backend MUST be protected by credentials stored in an `.env` file.
- **FR-013**: The system MUST record usage statistics to a MySQL database.
- **FR-014**: The application MUST handle database connection failures gracefully.
- **FR-015**: On mobile devices, the application MUST create a media session to allow control from the notification center.
- **FR-016**: All application text MUST be in Spanish (Spain).
- **FR-017**: The backend MUST have a single administrator role; no other roles are required.

### Non-Functional Quality Attributes
- **NFR-001**: The application MUST support up to 100 songs and 50 concurrent users.
- **NFR-002**: The primary security objective is to prevent unauthorized modification of content (playlists, songs). Standard web security practices (e.g., protection against XSS) should be followed, but no complex security measures for data protection are required as all data is considered public.
- **NFR-003**: While specific performance targets are not defined, the application should feel responsive and not have excessive loading times under the expected user load.

### Key Entities
- **Song**: Represents a single music track with attributes like ID, title, author, album, duration, and paths to all associated files (mp3, jpg, mp4, png, vtt).
- **Playlist**: An ordered list of Song IDs.
- **Configuration**: A set of parameters that define the application's behavior and appearance (e.g., theme, active playlist, UI element visibility).
- **Theme**: A set of colors, fonts, and style parameters that define the visual appearance of the UI.
- **User**: Represents a visitor, with associated preferences and statistics stored in `localStorage` and the backend database.
