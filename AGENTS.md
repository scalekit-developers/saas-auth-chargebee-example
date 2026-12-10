# AGENTS.md: Scalekit + Chargebee billing (saas-auth-chargebee-example)

Next.js 14 app that signs users in with Scalekit SSO, then runs Chargebee hosted checkout for that organization. Entry point: `app/api/auth/login/route.ts`.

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
| Redirect URI | `http://localhost:3000/auth/callback` |
| Login request | `GET http://localhost:3000/api/auth/login` |
| Scopes | `openid profile email offline_access` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

Billing reads the `oid` claim, so the user has to belong to an organization. The simulator's Test Organization covers that. Checkout uses a [Chargebee test site](https://www.chargebee.com/docs/billing/2.0/getting-started/sites-intro) and its [API keys](https://www.chargebee.com/docs/billing/2.0/site-configuration/api_keys), not the live site. The safe first run is that simulator login, then the test site.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these | yes |
| `SCALEKIT_REDIRECT_URI` | Must match the Redirect URI above. The sample is already that URL; leave it in step 2 | yes |
| `SCALEKIT_POST_LOGOUT_REDIRECT_URI` | Where logout sends the browser. Sample `http://localhost:3000`; leave it in step 2 | yes |
| `SCALEKIT_SCOPES` | Space-separated scopes. Sample is the Scopes row; leave it in step 2 | yes |
| `SCALEKIT_WEBHOOK_SECRET` | Webhook signing secret. The login path does not read it. Leave the sample in step 2 | no |
| `NEXT_PUBLIC_APP_URL` | Public base URL. Sample `http://localhost:3000` | yes |
| `CHARGEBEE_SITE`, `NEXT_PUBLIC_CHARGEBEE_SITE` | Test site subdomain, from the Chargebee test-site docs above | yes |
| `CHARGEBEE_API_KEY` | Test site full-access key. Settings → Configure Chargebee → API keys | yes |
| `CHARGEBEE_PUBLISHABLE_KEY`, `NEXT_PUBLIC_CHARGEBEE_PUBLISHABLE_KEY` | Publishable key from the same page | yes |
| `CHARGEBEE_PLAN_ITEM_PRICE_ID` | Product Catalog 2.0 item price id. Sample `growth-plan-monthly` | yes |
| `CHARGEBEE_GATEWAY_ACCOUNT_ID` | Test gateway id from Settings → Payment Gateways | yes |
| `CHARGEBEE_WEBHOOK_USERNAME`, `CHARGEBEE_WEBHOOK_PASSWORD` | Optional. Basic Auth on the Chargebee webhook. Empty skips the check | no |
| `DATABASE_URL` | SQLite path. Sample `file:./data/billing.db`. Created when the app loads | yes |

## Setup and run (from this folder)
```bash
npm install
npm run db:push
npm run dev
```

## Expected output
`Ready` on port 3000, then `Local: http://localhost:3000`. `GET /api/auth/login` returns `{"authUrl":"https://<your-env>/oauth/authorize?…"}` and sets an `oauth_state` cookie. Opening http://localhost:3000/login follows that URL. After the simulator login, the app opens `/guide` and shows the signed-in organization. `/billing` needs the `oid` claim from that organization.

## Scalekit calls
`new ScalekitClient(envUrl, clientId, clientSecret)` from `@scalekit-sdk/node` 2.x, `getAuthorizationUrl(redirectUri, { state, scopes })`, `authenticateWithCode(code, redirectUri)`, `validateToken`, `refreshAccessToken`, `getLogoutUrl`, `verifyWebhookPayload`.

## How to adapt
- Add a scope: put it in `SCALEKIT_SCOPES`. The login route passes that list to `getAuthorizationUrl`.
- Change the redirect: set `SCALEKIT_REDIRECT_URI` and the dashboard entry to the same URL.
- Force an organization or connection: the login route does not send `organizationId` or `connectionId`. Add them on the `getAuthorizationUrl` options in `app/api/auth/login/route.ts`.
- Point checkout at another plan: set `CHARGEBEE_PLAN_ITEM_PRICE_ID`.

## Gotchas
- `redirect_uri` mismatch: the Redirect URI in `.env` must match the dashboard entry exactly, including the port and path.
- Step 2 stays at 3 only when `SCALEKIT_REDIRECT_URI`, `SCALEKIT_POST_LOGOUT_REDIRECT_URI`, `SCALEKIT_SCOPES` and `SCALEKIT_WEBHOOK_SECRET` stay at their samples.
- `/billing` returns an error when the access token has no `oid`. Use the Test Organization.
- `lib/db/index.ts` opens SQLite when the module loads, and creates `data/` if it is missing. `npm run db:push` creates that directory, then the tables. drizzle-kit itself does not.
- `.agents/skills/chargebee-integration/` and `skills-lock.json` are already in git. Leave them. A new setup-skill install is gitignored.
