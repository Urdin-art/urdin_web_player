# Tasks: Urdin Web Player

**Input**: Design documents from `D:\Urdin\DEV\Urdin_web_player\specs\001-la-aplicaci-n`
**Prerequisites**: plan.md (required), research.md, data-model.md, contracts/

## Format: `[ID] [P?] Description`
- **[P]**: Can run in parallel (different files, no dependencies)
- Include exact file paths in descriptions

## Path Conventions
- **Web app**: `backend/src/`, `frontend/src/`

## Phase 3.1: Setup
- [ ] T001 Create project structure (`backend`, `frontend`) in the repository root.
- [ ] T002 [P] Initialize PHP project in `backend/` using `composer init`.
- [ ] T003 [P] Initialize React project in `frontend/` using `npx create-react-app frontend`.
- [ ] T004 [P] Configure linting for PHP in `backend/` (e.g., PHP_CodeSniffer with a `phpcs.xml` file).
- [ ] T005 [P] Configure linting for JavaScript in `frontend/` (e.g., ESLint with an `.eslintrc.json` file).

## Phase 3.2: Backend - Tests First (TDD)
- [ ] T006 [P] Write failing contract test for `GET /api/config` in `backend/tests/Api/ConfigTest.php`.
- [ ] T007 [P] Write failing contract test for `GET /api/playlist` in `backend/tests/Api/PlaylistTest.php`.
- [ ] T008 [P] Write failing contract test for `GET /api/song` in `backend/tests/Api/SongTest.php`.
- [ ] T009 [P] Write failing contract test for `POST /api/stats` in `backend/tests/Api/StatsTest.php`.
- [ ] T010 [P] Write failing contract test for `POST /api/admin/login` in `backend/tests/Api/Admin/LoginTest.php`.
- [ ] T011 [P] Write failing contract test for `GET /api/admin/songs` in `backend/tests/Api/Admin/SongsTest.php`.
- [ ] T012 [P] Write failing contract test for `POST /api/admin/songs` in `backend/tests/Api/Admin/SongsTest.php`.
- [ ] T013 [P] Write failing contract test for `PUT /api/admin/songs/{id}` in `backend/tests/Api/Admin/SongsTest.php`.
- [ ] T014 [P] Write failing contract test for `DELETE /api/admin/songs/{id}` in `backend/tests/Api/Admin/SongsTest.php`.

## Phase 3.3: Backend - Core Implementation
- [ ] T015 [P] Create `Song` model in `backend/src/Models/Song.php`.
- [ ] T016 [P] Create `Playlist` model in `backend/src/Models/Playlist.php`.
- [ ] T017 [P] Create `Configuration` model in `backend/src/Models/Configuration.php`.
- [ ] T018 [P] Create `Theme` model in `backend/src/Models/Theme.php`.
- [ ] T019 [P] Create `User` model in `backend/src/Models/User.php`.
- [ ] T020 Implement `GET /api/config` endpoint in `backend/src/Api/ConfigController.php`.
- [ ] T021 Implement `GET /api/playlist` endpoint in `backend/src/Api/PlaylistController.php`.
- [ ] T022 Implement `GET /api/song` endpoint in `backend/src/Api/SongController.php`.
- [ ] T023 Implement `POST /api/stats` endpoint in `backend/src/Api/StatsController.php`.
- [ ] T024 Implement `POST /api/admin/login` endpoint in `backend/src/Api/Admin/LoginController.php`.
- [ ] T025 Implement `GET /api/admin/songs` endpoint in `backend/src/Api/Admin/SongsController.php`.
- [ ] T026 Implement `POST /api/admin/songs` endpoint in `backend/src/Api/Admin/SongsController.php`.
- [ ] T027 Implement `PUT /api/admin/songs/{id}` endpoint in `backend/src/Api/Admin/SongsController.php`.
- [ ] T028 Implement `DELETE /api/admin/songs/{id}` endpoint in `backend/src/Api/Admin/SongsController.php`.

## Phase 3.4: Frontend - Component Scaffolding
- [ ] T029 [P] Create `Player` component in `frontend/src/components/Player.js`.
- [ ] T030 [P] Create `Playlist` component in `frontend/src/components/Playlist.js`.
- [ ] T031 [P] Create `Subtitles` component in `frontend/src/components/Subtitles.js`.
- [ ] T032 [P] Create `AlbumArt` component in `frontend/src/components/AlbumArt.js`.
- [ ] T033 [P] Create `Header` component in `frontend/src/components/Header.js`.
- [ ] T034 [P] Create `Footer` component in `frontend/src/components/Footer.js`.
- [ ] T035 [P] Create `TermsModal` component in `frontend/src/components/TermsModal.js`.
- [ ] T036 [P] Create `ContactModal` component in `frontend/src/components/ContactModal.js`.

## Phase 3.5: Frontend - Integration & Logic
- [ ] T037 Implement fetching configuration from `/api/config` in `frontend/src/App.js`.
- [ ] T038 Implement fetching playlist from `/api/playlist` in `frontend/src/App.js`.
- [ ] T039 Implement song playback logic in the `Player` component.
- [ ] T040 Implement "Mi Lista" functionality, including local storage persistence.
- [ ] T041 Implement PWA and offline support by creating a service worker and manifest file.

## Phase 3.6: Backend UI
- [ ] T042 [P] Create a visual editor for `global.json` in the backend administration panel.
- [ ] T043 [P] Create a visual editor for theme files in the backend administration panel.
- [ ] T044 [P] Create a visual editor for playlist files in the backend administration panel.
- [ ] T045 [P] Create a visual editor for the master song list in the backend administration panel.
- [ ] T046 [P] Implement file upload for songs and their assets in the backend administration panel.

## Phase 3.7: Frontend Theming
- [ ] T047 Implement the theme engine to load and apply styles from JSON files.

## Phase 3.8: Frontend Statistics
- [ ] T048 Implement logic to track and send song playback statistics to the backend.
- [ ] T049 Implement logic to track and send download statistics to the backend.

## Phase 3.9: Frontend Features
- [ ] T050 Implement the switch for animated album art (JPG/MP4) in the `AlbumArt` component.
- [ ] T051 Implement the 3-line subtitle rendering logic in the `Subtitles` component.

## Phase 3.10: Polish
- [ ] T052 [P] Write unit tests for frontend components in `frontend/src/components/`.
- [ ] T053 [P] Write unit tests for backend services in `backend/tests/`.
- [ ] T054 [P] Update `README.md` with setup and usage instructions.
- [ ] T055 Perform manual testing based on `quickstart.md`.

## Dependencies
- Backend tests (T006-T014) must be written before backend implementation (T015-T028).
- Backend models (T015-T019) should be created before the corresponding controller implementations.
- Frontend component scaffolding (T029-T036) can be done in parallel.
- Frontend integration (T037-T041) depends on both backend and frontend scaffolding.
- Backend UI (T042-T046) depends on backend implementation.
- Frontend theming, statistics, and features (T047-T051) depend on frontend scaffolding.
- Polish tasks (T052-T055) should be done last.

## Parallel Example
```
# Launch backend test creation in parallel:
Task: "Write failing contract test for GET /api/config in backend/tests/Api/ConfigTest.php"
Task: "Write failing contract test for GET /api/playlist in backend/tests/Api/PlaylistTest.php"

# Launch frontend component scaffolding in parallel:
Task: "Create Player component in frontend/src/components/Player.js"
Task: "Create Playlist component in frontend/src/components/Playlist.js"
```