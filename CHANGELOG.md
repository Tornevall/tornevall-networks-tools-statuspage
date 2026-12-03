# Changelog

## Unreleased

- Configure daily Dependabot checks for npm and github-actions with grouped security updates.
- Document private vulnerability reporting in SECURITY.md. No runtime, dependency constraints or release versions changed.

## 0.1.8 - 2026-11-27

- Discard stale status after a failed live refresh instead of continuing to show green current status or a Live label.
- Show unknown/unavailable status and resume normal presentation only after a new successful fetch; serialize refreshes.
- Add a deterministic green-to-unavailable-to-recovered rendering regression.

## 0.1.7 - 2026-10-14

- Bind the public page title explicitly to the Statuspage `--page-text` theme color so host-page heading rules cannot wash out the service name.
- Preserve automatic light/dark theme behavior by using the existing page-text variable instead of a fixed color.
- Add regression coverage for page-title color isolation.

## 0.1.6 - 2026-09-26

- Tone down degraded and outage-heavy pages by keeping overall, service and incident surfaces neutral while retaining status colors on compact icons, labels, history cells and accent borders.
- Namespace current-status modifier classes so generic status CSS from a hosting page cannot accidentally recolor the Statuspage client.
- Present service components as subtle neutral cards for easier scanning when several components are degraded at once.
- Add regression coverage for neutral surfaces, scoped status classes and the overall degraded-state class contract.

## 0.1.5 - 2026-09-14

- Add a compact 90-day daily status-history meter for each public component, with per-day operational, degraded, outage, maintenance and unknown states.
- Show backend-provided 24-hour and 30-day availability next to each component while keeping older backends compatible when history is not supplied.
- Add accessible per-day labels and date/availability details so history does not rely on color alone.
- Add regression coverage for history normalization, malformed history input, legacy payload fallback and rendered history output.

## 0.1.4 - 2026-09-11

- Separate page/canvas colors from card/surface colors so status content no longer inherits light-on-dark text when displayed on light status cards.
- Keep the dark-mode outer canvas while using high-contrast light cards with dark headings, component text, metadata and status colors.
- Add a focused theme regression test to preserve the dark-canvas/light-surface contrast contract.
- Repair the theme regression test path resolution so CI can complete the verified 0.1.4 production build and publish the corrected bundle.

## 0.1.3 - 2026-09-08

- Decouple the Tools production asset base from the canonical `/status` application route by building the CI-managed bundle for `/status-client/` while keeping pathname tenant selection on `/status`.
- Prevent nginx/front-controller deployments from treating a physical `public/status` directory as the public application route before Laravel can serve the SPA shell.
- Keep the generated production bundle source-free, linearly published and suitable for pinning at ToolsAPI `public/status-client` without Node/npm on the production host.
- Strengthen CI bundle checks so Tools production artifacts require `/status-client/assets/`, reject `/status/assets/`, and preserve `pathSlugPrefix: /status`.

## 0.1.2 - 2026-09-07

- Add a CI-managed `production` branch containing only the verified static bundle built from `main` with the canonical `/status/` asset base.
- Publish only after tests, type checking, production build and bundle-contract checks pass.
- Record the source repository revision and component version in safe `SOURCE.json` metadata so downstream ToolsAPI deployments can pin the exact reviewed bundle.
- Keep production-branch history linear and keep generated `dist/` out of source branches.

## 0.1.1 - 2026-09-07

- Add an optional `pathSlugPrefix` runtime setting so one deployed bundle can serve canonical tenant URLs such as `/status/{slug}` while retaining the configured default page at `/status/`.
- Validate pathname-derived slugs before they can be used in the public API request; nested, malformed or unsupported path content falls back to the configured default page.
- Clarify that ToolsAPI should publish the generated `dist/` bundle from a source checkout outside the public web root rather than serving the Vite/TypeScript source checkout directly.
- Keep the first-party public API contract unversioned at `GET /api/statuspage/{slug}`.

## 0.1.0 - 2026-08-21

- Bootstrap the standalone React/Vite/TypeScript status-page application.
- Add runtime configuration for independently hosted installations, with the ToolsAPI `tools` page as the default deployment configuration.
- Consume the unversioned ToolsAPI public endpoint at `/api/statuspage/{slug}`.
- Normalize the ToolsAPI page, component, incident and published incident-update payload without requiring Laravel or Blade at runtime.
- Add overall status, component/service, incident and history presentation.
- Add automatic refresh, stale-data presentation and API-unavailable handling.
- Make production asset paths portable between `/status/` and a dedicated status hostname.
- Add SPA fallback routing so direct navigation and reloads resolve through the generated `dist/index.html` entry point.
- Treat `dist/` as generated deployment output instead of committing CI-generated bundles back to pull-request branches.
- Add tests and GitHub Actions validation for test, typecheck and production build output.
- Repair the initial CI typecheck configuration by separating Vite and Vitest configuration.
