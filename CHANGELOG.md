# Changelog

## v1.3.1 — 2026-12-02

**Changed**
- The built card now lives in `dist/more-info-card.js`. HACS installs only that file, instead of also copying the build setup (`rollup.config.js`) next to the card. The resource URL stays the same.

## v1.3.0 — 2026-11-29

First release of this fork of thomasloven/lovelace-more-info-card (v1.2.0).

**Fixed**
- Vacuum area selection: navigating inside the vacuum's more-info (choosing areas) works inside the card.
- Modern more-info controls (light, climate, vacuum and others) no longer get an extra legacy entity row under their own state header.
- Favourite light colours and other extended entity-registry data reach the controls.
- No duplicate rows after many state updates or card-mod changes; observers are cleaned up when the card is removed.

**Added**
- Options `show_state`, `show_attributes`, `show_state_header`, `show_name`, `show_effects`, `show_history`, `show_logbook`, scoped to this card only (no global style changes, no card-mod needed).
- Options `width`, `height` and `max_height`; content scrolls when it is taller than the card.

**Changed**
- The card no longer adds the entity's name as a title automatically. Set `title` to keep a header.

Tests: navigation and HA-protocol compatibility suites (`npm test`); GitHub Actions runs them.
