# Scalekit managed login: browser → Scalekit SSO

An Express app that signs a user in with Scalekit's hosted login and shows their profile. Scalekit handles login, so the code never stores a long-lived token of its own.

**Apps:** this app · **Scalekit:** SSO, sessions

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/managed-loginbox-expressjs-demo.
If the current folder isn't this example in a clone of that repo, run
`git clone https://github.com/scalekit-developers/managed-loginbox-expressjs-demo.git` and `cd managed-loginbox-expressjs-demo`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** open http://localhost:3000/scalekit-login and the browser goes to your environment's `/oauth/authorize`. Sign in with any `@example.com` address, complete Scalekit's SSO simulator, and the profile page shows your name and email.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

## Prerequisites

- Node.js 20+ and npm, or [Bun](https://bun.sh)
- A [Scalekit](https://scalekit.com) account

## Run it yourself

Clone the repo:

```bash
git clone https://github.com/scalekit-developers/managed-loginbox-expressjs-demo.git
cd managed-loginbox-expressjs-demo
```

1. In the Scalekit dashboard, open **Developers → Settings → API Credentials** and copy the environment URL, client ID and client secret. Under **Authentication → Redirect URLs**, add `http://localhost:3000/api/callback`.
2. `cp .env.example .env` and paste the three Scalekit values. Replace `SESSION_SECRET` and `JWT_SECRET` with long random strings. Each variable has a one-line comment.
3. Install, build the CSS, and run with npm:

   ```bash
   npm install
   npm run build:css
   npm start
   ```

4. Open http://localhost:3000 and choose the Scalekit login, or open http://localhost:3000/scalekit-login.

Bun works too. There is a `bun.lockb` and no npm lockfile:

```bash
bun install
bun run build:css
bun run dev
```

The local demo user on the home page is `demo@example.com` / `demo123`. SSO does not use that password.

![Login page](public/images/login-page.png)

## How it works

| Step | What happens | Scalekit call |
|---|---|---|
| 1 | `GET /scalekit-login` redirects to the authorize URL with `openid profile email offline_access` and `prompt=create` | `getAuthorizationUrl` |
| 2 | Scalekit redirects to `GET /api/callback`. The app exchanges the code at `/oauth/token` and stores the session | HTTP `POST` (not the SDK) |
| 3 | `/profile` renders the ID token claims | |
| 4 | Logout with an ID token redirects to `{SCALEKIT_ENVIRONMENT_URL}/end_session` | |

SDK: `@scalekit-sdk/node` 2.24+. `import { Scalekit }` is the 2.x client.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `redirect_uri` mismatch | The dashboard URL must be `http://localhost:3000/api/callback`. It is hard-coded in `server.js` and does not follow `PORT` |
| Unstyled page | Run `npm run build:css` (or `bun run build:css`). The templates load `/css/output.css` |
| Login returns the home page with an error | Check the three `SCALEKIT_` values in `.env`, then restart `npm start` |

## Files

`server.js` (routes and Scalekit client) · `views/` (EJS) · `public/css/input.css` (Tailwind source) · `.env.example`
