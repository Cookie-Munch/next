# Changelog: @cookiemunch/next

Every published release, newest first. Dates are the day the version was cut.

## 0.4.1 (2026-11-29)

- Changed: depends on `@cookiemunch/react` ^0.8.0, so `ConsentIdentity` (with `tokenUrl`) is exported from `@cookiemunch/next`. 0.4.0 still pinned ^0.7.0 (SlideCold).

## 0.4.0 (2026-11-25)

- Added: `<CookieMunchTag>` for client layouts, and every `@cookiemunch/react` export (`RightsLink`, `CookieDeclaration`, …) from `@cookiemunch/next`.

## 0.3.2 (2026-11-12)

- Changed: `<CookieMunchScript>` follows the site's `embedChannel`. A pinned site gets that release's `/v/<version>/consent.js` with `integrity` and `crossorigin="anonymous"`, read from `GET /v1/embed?cbid=` and cached for five minutes. A stable site keeps the floating tag.
- Added: `version` and `integrity` props, to pin a release from code, and `storedPinnedEmbed(cbid, apiBase?)`.

## 0.3.1 (2026-11-11)

- Added: `<CookieDeclarationServer cbid lang revalidate>`, a Server Component that puts the cookie declaration into the server HTML from the public feed; the embed draws the live table over it. Also `getCookieDeclaration` and `declarationHtml`.

## 0.3.0 (2026-11-11)

- Changed: `<CookieMunchScript>` no longer defaults `blockingMode` to `auto`. Without the prop it uses the site's stored `blocking.mode`, read from the public config and cached for five minutes. A prop that disagrees with the stored mode logs a warning. It is now an async Server Component.
- Added: `nonce` and `excludePaths` props on `<CookieMunchScript>`.
- Added: `onConsentCategory` and `useConsentTransition`, re-exported from `@cookiemunch/react` 0.7.0.
- Added: `cookieMunchOrigins({ cbid })`, which returns the CSP sources as JSON for a build step to save, and `cookieMunchCspDirectives(origins, { nonce?, extra? })`, which builds each request's policy synchronously in `proxy.ts` or middleware.

## 0.2.1 (2026-11-05)

- `hasConsent` and `onConsentChange` now come from `@cookiemunch/react`. Nothing changes for callers.

## 0.2.0 (2026-11-05)

- `hasConsent(category)` and `onConsentChange(fn)`, which replays a decision made before it subscribed.

## 0.1.1 (2026-10-30)

- Fixed: `cookieMunchCsp` keeps a manifest's `'sha256-…'` / `'sha384-…'` / `'sha512-…'` hash sources as written instead of treating them as origins.

## 0.1.0 (2026-10-24)

- Added: `<CookieMunchScript cbid culture? blockingMode? env? />`, `cookieMunchCsp({ cbid, extra? })` and `cookieMunchHeaders()` for `next.config`, and the `@cookiemunch/react` hooks re-exported.
