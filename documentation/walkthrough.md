# Walkthrough - Immich Pinterest

Created and deployed a Pinterest-style photo gallery web application connected to your local Immich instance.

---

## Deployment & Repository Status

- **GitHub Repository**: [https://github.com/dushyantahuja/Immich-Pinterest](https://github.com/dushyantahuja/Immich-Pinterest)
- **Server Deployment**: Running on `~/docker-configs/immich-pinterest` with Traefik routing and port 8041.
- **Traefik Hostname**: [http://random.newserver.local](http://random.newserver.local)
- **Direct Server URL**: [http://192.168.79.2:8041](http://192.168.79.2:8041)

---

## 2026-11-17: Display Original Image Path in Detail Modal

### Summary of Changes
When clicking a photo card or "View" to inspect the image in the Lightbox detail modal, the popup now displays the photo's original server/disk file path alongside EXIF metadata (camera, lens, exposure, location, date).

### Details Implemented
1. **API Normalisation ([`js/api.js`](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/js/api.js))**:
   - Preserved `raw.originalPath` as `originalPath` on the normalised asset object.
   - Added demo file paths for offline/demo assets.
2. **Detail Modal Layout ([`index.html`](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/index.html))**:
   - Added a dedicated File Path entry (`#modal-path`) in `.exif-grid` with a standard folder icon.
3. **Modal Population ([`js/app.js`](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/js/app.js))**:
   - Populated `#modal-path` with `asset.originalPath` and added full-path hover tooltip in `openDetailModal()`.
   - Automatically hides the row if `originalPath` is absent.
4. **Responsive Styling ([`css/style.css`](file:///Users/dushyantahuja/Projects/Immich%20Pinterest/css/style.css))**:
   - Added `flex-shrink: 0` to `.exif-icon` to prevent icon distortion on long paths.
   - Added `overflow-wrap: anywhere` and `user-select: text` to `.exif-text` to ensure long file paths wrap seamlessly and can be easily selected/copied.
