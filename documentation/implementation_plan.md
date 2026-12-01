# Implementation Plan - Immich Pinterest

Build a Pinterest-style masonry image gallery web app that pulls random photos from a local Immich instance (`http://192.168.79.2:2283`).

## Proposed Architecture & Features

### 1. Project Setup & Git Initialization
- Create `/Users/dushyantahuja/Projects/Immich Pinterest`
- Initialize Git repository with proper `.gitignore` and `README.md`
- Use Vite with modern Vanilla JavaScript and Vanilla CSS for high performance, zero runtime overhead, and built-in dev proxy (to eliminate CORS issues when fetching from `http://192.168.79.2:2283`)

### 2. Immich API Integration
- **Random Assets Endpoint**: `POST /api/search/random` with customizable batch size and filters (e.g., `isFavorite`)
- **Image URLs**: 
  - Thumbnail / Preview: `GET /api/assets/{id}/thumbnail?size=preview` (or `?size=thumbnail`)
  - Full Resolution: `GET /api/assets/{id}/original` or high-res preview
- **Deep Links**: Direct link to open the photo in Immich (`http://192.168.79.2:2283/photos/{id}`)
- **Authentication & Proxying**:
  - Support entering API key via UI Settings dialog (saved to `localStorage`) or `.env`
  - Built-in Vite proxy `/api` -> `http://192.168.79.2:2283/api` + direct mode fallback to handle CORS seamlessly

### 3. Pinterest-Style Masonry UI
- **Masonry Grid**: Fluid column layout with varied aspect ratios, responsive from 1 to 6 columns based on viewport width
- **Cards & Micro-interactions**:
  - Image load placeholders with shimmer skeleton effects
  - Pinterest hover overlay with action buttons: *Zoom*, *Open in Immich*, *Favorite*, *Copy Link*
  - Asset metadata badge (date taken, camera model if available)
- **Infinite Scrolling & Shuffle**:
  - Automatically loads more random images as you scroll down
  - "Shuffle Now" button with smooth refresh animation
  - Auto-slideshow / ambient mode toggle
- **Lightbox / Detail Modal**:
  - Full-screen view with EXIF metadata (camera, lens, shutter speed, ISO, location, date)
  - Navigation between photos (arrow keys / swipe)
- **Settings & Demo Mode**:
  - Config drawer for Immich Server URL and API Key
  - Connection status indicator (Connected / Disconnected / Testing)
  - Sample / Demo data fallback so the user can test the UI immediately even without an active API key

---

## User Review Required

> [!NOTE]
> Immich requires an API key to access `/api/search/random` and asset thumbnails unless accessing public shared albums. The app will provide a secure Settings modal in the UI to input and save the API key in browser `localStorage`, plus an `.env` option.

---

## Proposed Changes

### Project Structure

#### [NEW] [package.json](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/package.json)
- Project dependencies (`vite`), scripts (`dev`, `build`, `preview`)

#### [NEW] [vite.config.js](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/vite.config.js)
- Vite configuration with API proxy to `http://192.168.79.2:2283`

#### [NEW] [index.html](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/index.html)
- Main HTML entry point with semantic structure, header, masonry container, modal, and settings drawer

#### [NEW] [src/style.css](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/src/style.css)
- Pinterest-style masonry styles, responsive breakpoints, smooth animations, dark/light theme tokens

#### [NEW] [src/main.js](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/src/main.js)
- App state management, infinite scroll trigger, modal viewer, settings handler

#### [NEW] [src/immichApi.js](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/src/immichApi.js)
- Immich API client (`getRandomPhotos`, `getAssetThumbnailUrl`, `testConnection`, demo data fallback)

#### [NEW] [.gitignore](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/.gitignore)
- Git ignore for `node_modules`, `.env`, `dist`

#### [NEW] [README.md](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/README.md)
- Documentation on setup, running, and configuring API key

---

## Verification Plan

### Automated / Build Verification
- Run `git status` to verify clean initial Git repository
- Run `npm install` and `npm run build` to verify clean build without syntax errors

### Manual & Interactive Verification
- Start local dev server (`npm run dev`)
- Test loading random photos from Immich API with proxy
- Test responsive Pinterest masonry grid, infinite scroll, lightbox modal, and settings drawer
