---
name: service-worker-pwa
description: Implement, debug, and optimize Progressive Web Apps in Next.js (App Router) with service workers, push notifications, and installability. Use when requests mention Next.js PWA setup, app/manifest.ts, public/sw.js, navigator.serviceWorker.register, updateViaCache, web-push with Server Actions, HTTPS local testing, security headers in next.config.js, Serwist integration, or Lighthouse PWA issues in Next.js.
---

# Service Worker PWA (Next.js)

## Overview

Use this skill to build or fix a production-ready PWA in Next.js App Router with explicit service worker lifecycle, push notification support, and safe deployment behavior.

## Workflow

1. Inspect existing Next.js PWA files and routing mode.
2. Implement manifest and icon set.
3. Implement service worker registration and `public/sw.js`.
4. Implement push subscriptions with Server Actions when needed.
5. Secure service worker delivery and validate in HTTPS.

## 1) Inspect Project State

Check these paths first:
- `app/manifest.ts` or `app/manifest.json`
- `public/sw.js`
- Client component that registers the service worker
- `app/actions.ts` (if push notifications are required)
- `next.config.js` or `next.config.ts` for headers

If `pages/` and `app/` coexist, keep changes isolated to App Router conventions unless the user asks for Pages Router support.

## 2) Implement Manifest and Installability

Prefer `app/manifest.ts` (MetadataRoute) for typed configuration.

Minimum fields:
- `name`, `short_name`, `description`
- `start_url`, `display`
- `background_color`, `theme_color`
- icon entries that point to files in `public/`

If install UX is requested, add progressive enhancement only. Do not depend on `beforeinstallprompt` for iOS behavior.

## 3) Implement Service Worker in Next.js

Use Next.js defaults from the official guide:
- Create `public/sw.js`.
- Register from a client component with `scope: '/'` and `updateViaCache: 'none'`.
- Keep the worker deterministic and conservative with caching.

For push-only use cases, handle `push` + `notificationclick` first.
For offline navigation support, add fetch strategy logic explicitly and test fallback behavior.

## 4) Implement Push Notifications (Optional)

When push is requested:
- Manage subscription in a client component.
- Use Server Actions (`app/actions.ts`) with `web-push` to send notifications.
- Require env vars:
  - `NEXT_PUBLIC_VAPID_PUBLIC_KEY`
  - `VAPID_PRIVATE_KEY`

Persist subscriptions in a real datastore for production (in-memory examples are demo-only).

## 5) Security, Testing, and Delivery

Apply headers in `next.config.js`:
- Global hardening headers.
- Service worker headers on `/sw.js`:
  - `Content-Type: application/javascript; charset=utf-8`
  - `Cache-Control: no-cache, no-store, must-revalidate`
  - restrictive `Content-Security-Policy`

Validation checklist:
- Run local HTTPS with `next dev --experimental-https`.
- Validate registration/scope/update in DevTools.
- Validate manifest + installability + push permissions.
- Run Lighthouse and fix PWA reliability issues.

## Decision Notes

- Static export (`output: 'export'`): move away from Server Actions and move header control to your proxy/CDN.
- Full offline strategies in Next.js: consider Serwist integration when requested. Note that the plugin path referenced by Next.js currently requires webpack configuration.

## References

Load as needed:
- [references/strategies-and-snippets.md](references/strategies-and-snippets.md): Next.js App Router file map, code templates, and troubleshooting.