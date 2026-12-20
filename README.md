# Vexlora

Vexlora is an English-language international gaming and editorial platform. The repository is being developed incrementally; the current milestone is the Phase 1 architecture, design system, Firebase boundary, and public homepage.

## Current status

- Implemented: responsive homepage, game search on the homepage, global metadata, robots and sitemap endpoints, security headers, Firebase client/Admin initialization boundaries, session-cookie endpoint, role-check helper, Zod request validation, Firestore-backed rate limiting, Firestore and Storage rules, environment template, and shadcn/ui foundation.
- Not yet implemented: production login UI/provider flow, CMS and article routes, original playable Phaser games, score validation, affiliate redirect/management, analytics dashboards, AI assistants, admin screens, and full security/performance test suites.
- The homepage links are design entry points; most destination routes are planned and are not yet implemented.

## Requirements

- Node.js 20.9 or newer and npm.
- A Firebase project for Auth, Firestore, and Storage. Local UI development does not require Firebase credentials; Firebase-dependent API operations do.
- Java 21 or newer for the Firebase Emulator Suite.

## Local development

```powershell
npm install
Copy-Item .env.example .env.local
npm run dev
```

Open <http://localhost:3000>. Fill in Firebase Web App values in `.env.local` to enable client SDK initialization. Add Firebase Admin credentials and a random `RATE_LIMIT_HASH_SECRET` before calling the session endpoint. Never add real values to `.env.example` or source control.

Useful checks:

```bash
npm run lint
npm run typecheck
npm run build
```

## Firebase and security

1. Create separate Firebase projects for development, staging, and production. Register a Web App and enable only the authentication providers you intend to support.
2. Deploy `firestore.rules` and `storage.rules`. Do not use the Admin SDK from browser code; Admin credentials are server-only.
3. Set server credentials in the environment's secret manager. `FIREBASE_ADMIN_PRIVATE_KEY` may contain escaped newlines.
4. Assign `role` custom claims only from a trusted administrative process. A user-editable Firestore profile never grants a role.
5. Run the Firebase Emulator Suite before changing rules or authorization flows. Emulator configuration is in `firebase.json`.

Firestore rules intentionally deny direct writes to scores, analytics, affiliate records, audit logs, and rate-limit records. Trusted server code owns these operations. See [docs/FIRESTORE.md](docs/FIRESTORE.md).

## Deployment

- **Vercel:** import the repository, configure `NEXT_PUBLIC_SITE_URL` and Firebase public settings, then add Admin credentials and rate-limit secrets as encrypted environment variables separately for Preview/Staging and Production. Preview deployments must use non-production Firebase projects.
- **Cloudflare:** use Cloudflare DNS/WAF/CDN in front of Vercel. Keep the origin protected and forward only verified proxy headers. Do not cache authenticated or administrative responses.
- Enforce HTTPS at the edge. Add domain-specific CSP entries only when a reviewed integration requires them.

## Analytics and privacy

Firebase Analytics initialization is browser-only and guarded by capability detection. Call `getFirebaseAnalytics()` only after the site's consent flow grants analytics permission. The measurement ID is public configuration, not a secret. Google Search Console verification and ownership are configured in the search provider, not committed to this repository.

## SEO

The initial site is English-only and emits no hreflang tags. The sitemap and robots endpoints use `NEXT_PUBLIC_SITE_URL`; replace the example domain before publishing. Localized routes should only be added when their content provides actual regional value, and hreflang should be added as a complete reciprocal set.

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for trust boundaries, deployment topology, and the staged roadmap. The long-term route and feature inventory from the product brief is not represented as complete functionality yet.
