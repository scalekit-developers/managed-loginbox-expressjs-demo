# AGENTS.md: Scalekit managed login box (.)

Node Express app that signs users in with Scalekit SSO: `/scalekit-login` redirects to Scalekit, and `/profile` shows the ID token claims. Entry point: `server.js`.

## How to run this example
1. Install Scalekit's setup skill: `npx skills add scalekit-inc/authstack --skill setup-saaskit`, then read `.agents/skills/setup-saaskit/SKILL.md`. This example's code is complete, so the skill's part is the dashboard: where the API credentials live, and how to set up the redirect URI below. Step 2 is how the credentials reach `.env`.
   Done when: `.agents/skills/setup-saaskit/SKILL.md` exists.
2. Run `cp .env.example .env`. The developer pastes the three `SCALEKIT_` values into `.env` themselves. Ask them for the other values in the env table, and write those in.
   Done when: `diff <(grep '^SCALEKIT_' .env.example) <(grep '^SCALEKIT_' .env) | grep -c '^>'` prints 3 (all three changed from the samples) and every required variable has a value. These commands print counts only; values stay in `.env`.
3. The developer adds the Redirect URI below under Authentication → Redirect URLs in the Scalekit dashboard.
   Done when: they confirm it is saved.
4. Run the "Setup and run" commands, then open the login page.
   Done when: the output matches "Expected output". Give the developer the test login below.

When a run fails, give the developer the printed message and its next step. Fixes belong in their dashboard or `.env`; the code stays as cloned.

## Scalekit setup
| Setting | Value |
|---|---|
| Redirect URI | `http://localhost:3000/api/callback` |
| Login request | `GET http://localhost:3000/scalekit-login` |
| Scopes | `openid profile email offline_access` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

No extra organization or SSO connection. Scopes and `prompt=create` are set in `server.js` on `GET /scalekit-login`. The code exchange after the callback is a direct `POST` to `{SCALEKIT_ENVIRONMENT_URL}/oauth/token`, not an SDK call.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |
| `PORT` | Listen port. Sample `3000`. The Redirect URI does not follow this value | yes |
| `NODE_ENV` | `development` or `production`. Sample `development` | no |
| `DEMO_USER_EMAIL` | Email on the local demo user record. Sample `demo@example.com` | yes |
| `SESSION_SECRET` | Any long random string. Signs the session cookie | yes |
| `JWT_SECRET` | Any long random string. This app's own JWT checks, not the Scalekit token | yes |
| `DEMO_USER_PASSWORD` | Sample `demo123` for the README. `server.js` does not read it | no |
| `CSRF_SECRET` | Sample only. No route reads it | no |

## Setup and run (from this folder)
```bash
npm install
npm run build:css
npm start
```

## Expected output
`Server is running in development mode on port 3000`. Opening http://localhost:3000/scalekit-login redirects to `https://<your-env>/oauth/authorize?…`. After the simulator login, the app redirects to `/profile` and shows the name and email from the ID token.

## Scalekit calls
`new Scalekit(envUrl, clientId, clientSecret)` from `@scalekit-sdk/node` (the 2.x `ScalekitClient` alias), `getAuthorizationUrl`. Token exchange and refresh use `axios` against `/oauth/token`. Logout redirects to `{SCALEKIT_ENVIRONMENT_URL}/end_session`.

## How to adapt
- Add a scope: edit the `scopes` array in the `/scalekit-login` route.
- Force an organization or connection: add `organizationId` or `connectionId` to that route's options object. The SDK sends them as `organization_id` and `connection_id`.

## Gotchas
- `redirect_uri` mismatch: the Redirect URI in `.env` must match the dashboard entry exactly, including the port and path.
- The Redirect URI is hard-coded to `http://localhost:3000/api/callback` in `server.js`. Changing `PORT` does not change it.
- `DEMO_USER_PASSWORD` and `CSRF_SECRET` are in `.env.example` and are not read. The demo password is the hash already in `server.js`. There is no `/api/csrf-token` route.
- Do not add a lockfile. `bun.lockb` stays. This setup uses npm, which needs no lockfile here (`npm install`).
