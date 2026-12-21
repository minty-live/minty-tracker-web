# Client Tracker — Frontend (`minty-tracker-web`)

Static frontend for the Client Tracker: `public/index.html` (markup + styles) plus
`public/app.js` (logic), talking over HTTP to the tracker API, the `minty-tracker-api` repo
(Django on pettycashv3). The repo was `tracker` until 2026-12-16.

- **Backend / API** (`minty-tracker-api`) owns the database connection, each company's time
  zone (`display_timezone`) and the shared-password gate.
- **This repo** is just the table UI, and it is read-only: it `fetch()`es `GET /api/tracker` and
  sends the shared password as HTTP Basic Auth on every request. Each row's datetimes are shown
  in that company's own time zone.

## Where it runs

| Branch | Frontend | API |
|---|---|---|
| `main` (production) | `https://tracker.dailyminty.com` | `https://tracker-api.dailyminty.com` |
| `development` | `https://dev-tracker.dailyminty.com` | `https://dev-tracker-api.dailyminty.com` |

The Vercel project `minty-tracker-web` (plain static files: no framework, no build, Vercel serves
`public/`) is managed by Terraform in `minty-infra/tracker.tf`, together with its domains and
`API_BASE`. Work happens on `development`, then `main` fast-forwards. A push to `development`
deploys dev-tracker; production never deploys itself (2026-12-21): Redeploy the latest production
deployment in Vercel with "Use project's Ignore Build Step" unticked, and the API by Render's
Manual Deploy.

## Configuration

The only thing this frontend needs to know is **where the API is**. It is not hardcoded: the
Vercel variable `API_BASE` (set by `minty-infra/tracker.tf`; production's covers previews of
every branch, development's only the `development` branch) is served by the tiny function
[`api/config.js`](api/config.js) at `/api/config`, which `public/app.js` fetches on load. A
deployment keeps the value it was built with, so redeploy after changing it.

**Per-visit override**: open the page with `?api=` once, e.g.
`https://tracker.dailyminty.com/?api=https://dev-tracker-api.dailyminty.com`; it is remembered in
the browser's localStorage and takes priority over `API_BASE`.

### Password

Access is gated by a **single shared password**, enforced by the backend. The
frontend prompts for it on first load, keeps it in `sessionStorage` (so it is
gone when the tab closes), and sends it as HTTP Basic Auth on every request. It
is never stored in this repo or in Vercel.

The password itself lives only in the **API's** environment, as `TRACKER_PASSWORD` on Render
(`tracker_passwords` in `minty-infra`'s tfvars). To rotate it, change it there, push it to the
Render service (see `minty-infra/tracker.tf`) and redeploy; open tabs get a `401` on their next
request and re-prompt.

The Basic Auth username is a fixed placeholder (`tracker`) that the backend
ignores — only the password is checked.

> **This is a lock, not an audit trail.** Because everyone shares one password,
> the logs can show that *someone* authorized loaded the data, never *who*. If
> that distinction ever matters for this client data, this design needs to
> change to per-user accounts.

### The API must allow this origin (CORS)

The frontend and the API are on different domains, so the API lets in only its environment's
frontend origin (`TRACKER_ALLOWED_ORIGINS`, set by `minty-infra/tracker.tf`; never `*`, which is
invalid with credentials). It allows the `Authorization` header and answers the `OPTIONS`
preflight without a password.
