# Changelog

All notable changes to **Trazo** will be documented in this file.

## [1.0.1] - 2026-12-01

### Fixed
- **Full-page screenshot capture (`content.js`)**:
  - Added automatic detection of inner scroll containers (`overflow-y: auto | scroll | overlay`) and `document.body` scrolling for SPAs, dashboards, and `overflow: hidden` layouts where `window.scrollY` stays at `0`.
  - Forced instant scrolling (`behavior: 'instant'`, overriding CSS `scroll-behavior: smooth` and `scroll-snap-type`) and guaranteed DOM/style/scroll restoration in `finally`.
  - Protected `fixed`/`sticky` hiding so scroll containers, their ancestors, and full-viewport shells are never hidden mid-capture.
  - Added rate-limited `captureVisibleTab` calls (`550ms` spacing) with quota retry and DPR-safe canvas height capping.
- **PNG download & clipboard copy (`content.js`)**:
  - Added synchronous pure-JS `dataUrlToBlob` + `URL.createObjectURL` to bypass Chrome's ~2 MB `data:` URL download limit and strict page CSP `connect-src` restrictions.
  - Appended the temporary `<a download>` element inside the Shadow DOM so `onWindowClick` does not intercept and cancel the download while the gallery is open.

## [1.0.0] - 2026-11-25

### Added
- Initial public release of **Trazo — Technical Screenshot for Google Chrome** (Manifest V3).
- One-handed HUD with `Element` (pin & parent/child DOM zoom), `Area` (drag or two-click), and `Page` (viewport or full-page stitch) modes.
- Optional technical badge (`Info: ON / OFF`), automatic clipboard copy, local `IndexedDB` history gallery, and full EN/ES `chrome.i18n` localization.
