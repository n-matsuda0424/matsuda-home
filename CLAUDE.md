# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`index.html` is the entire application — a single self-contained HTML file (CSS in a `<style>` block, JS in a `<script>` block, no separate files). It's "仕入れサポート" (Sourcing Support), an internal tool for マツダホーム株式会社 (Matsuda Home), a real-estate company. It helps staff:

1. Drop pins on a map for candidate properties (vacant land / vacant houses / buildings).
2. Look up the registered owner via Japan's 登記情報提供サービス (touki.or.jp) registry service, extracting owner name/address/地番 (lot number) from a downloaded 謄本 (registry certificate) PDF using the Claude API.
3. Generate a direct-mail (DM) solicitation letter per property and queue it for mailing.
4. Export the mailing queue as a CSV for a mail-fulfillment vendor.

There is no build system, package manager, backend, or test suite — it's opened directly as a static HTML file (or served as a static asset, e.g. GitHub Pages).

## Development workflow

- Edit `index.html` directly; there is nothing to install or compile.
- To preview, open the file in a browser directly, or serve the directory locally (e.g. `python3 -m http.server`) — a local server is preferable to `file://` if testing geolocation or fetch calls, which some browsers restrict on `file://`.
- No lint/test/build commands exist. Verify changes manually in a browser.
- All data is stored in the browser via `localStorage` under two keys: `mh_props` (properties) and `mh_queue` (mail queue). There is no server-side persistence — clearing site data wipes all entered properties/queue state.

## Architecture

Everything lives in one global scope inside the `<script>` tag at the bottom of `index.html`. Key pieces:

- **State**: two arrays, `properties` and `queue`, loaded from/saved to `localStorage` via `load()`/`save()`. Every mutation calls `save()` immediately (no debouncing).
- **Three tabs / views** (`#view-map`, `#view-list`, `#view-queue`), toggled by `switchTab()`, which shows/hides `.view` elements and re-renders the target view (`renderList()` / `renderQueue()`) on switch.
- **Map (Leaflet)**: `initMap()` sets up a Leaflet map over OpenStreetMap tiles (dark-filtered via CSS). Tapping the ＋ FAB enters "tap mode" (`enterTapMode`/`exitTapMode`); the next map click (`onMapClick`) reverse-geocodes the coordinates via the free Nominatim API (`reverseGeocode`) and opens the add-property modal pre-filled with the address.
- **Property CRUD**: a single modal (`#modal`) is reused for both add and edit, gated by the `editingId` variable (`null` = add mode). `openAddModal()` / `openEditModal(id)` populate the form; `saveProperty()` reads the form and upserts into `properties`; `deleteProperty(id)` removes the property and any queue entry referencing it.
- **Owner lookup workflow** (inside the modal, "STEP 1/2/3"): links out to touki.or.jp for 地番 lookup and 謄本 download, then `handlePDF()` base64-encodes the selected PDF and calls the Claude API (`api.anthropic.com/v1/messages`, model `claude-sonnet-4-20250514`) with the PDF as a `document` content block, asking for owner name/address/地番 as JSON. **Note**: this fetch has no `x-api-key`/`anthropic-version` headers or CORS proxy, so it will fail as-is when called directly from the browser — calling the Anthropic API from client-side JS also isn't viable long-term since it would require exposing an API key in the page. If asked to fix/finish this feature, it needs a backend/proxy to hold the API key.
- **DM generation**: `genDM(p)` builds a fixed Japanese letter template string per property (hardcoded company name/phone). `addToQueue(id)` requires an owner to already be set, then pushes `{id, propertyId, dm, createdAt}` onto `queue` and marks the property `status: 'queued'`.
- **Queue → CSV**: `exportCSV()` builds a UTF-8 (BOM-prefixed) CSV of owner name/address, property address, 地番, and DM text, and triggers a client-side download via a `data:` URI.
- **Status lifecycle**: a property's `status` moves `new` → `queued` (added to mail queue) → `sent` (via `markSent`, which also removes it from `queue`); `removeFromQueue` reverts a queued property back to `new`.
- **Rendering**: list/queue views are rendered by string-concatenating template literals into `innerHTML` (`cardHTML()`, `renderList()`, `renderQueue()`) — no framework, no virtual DOM. Marker icons/colors are keyed by property `type` (`land`/`house`/`building`) via the `typeColors`/`typeLabels`/`pin-*` CSS class maps; keep these three in sync when adding a new property type.

## Conventions

- UI copy and all user-facing strings are Japanese; keep new strings consistent with the existing tone (polite/business Japanese).
- CSS custom properties in `:root` (`--bg`, `--surface`, `--accent`, etc.) define the dark theme — reuse them rather than hardcoding colors.
- IDs generated for new properties/queue entries use `Date.now().toString()`; there's no UUID library.
- External dependencies are loaded via CDN `<script>`/`<link>` tags (Leaflet, Google Fonts) — there is no `node_modules`/bundler, so any new dependency should follow the same CDN-script pattern rather than introducing a build step, unless explicitly asked to add one.
