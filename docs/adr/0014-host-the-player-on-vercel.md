# 0014. Host the player on Vercel

- Status: Accepted
- Date: 2026-12-06

## Context

[ADR 0006](0006-offline-first-pwa-on-github-pages.md) hosted the player on
GitHub Pages under the account's shared `*.github.io` origin. The repository
moved from the `nullthrone` organization to `t11z`. GitHub does not redirect
Pages sites when a repository changes owner, so the player's origin changed
anyway. The maintainer's applications now live under their own domain
`tsprock.dev`, whose DNS is managed at Vercel; documentation sites stay on
GitHub Pages.

## Decision

- The player is served by **Vercel** at <https://lexvm.tsprock.dev/>.
  [`vercel.json`](../../vercel.json) runs `npm ci` and `npm run build` at the
  repository root (the npm workspaces need the root install) and serves
  `apps/web/dist`. Vercel deploys every push to `main`.
- The GitHub Pages workflow is removed.
- Everything else in ADR 0006 stands: PWA with a hand-written service
  worker, relative base and hash routes, the single-file
  `lexvm-offline.html` (served next to the app and attached to every GitHub
  Release), no network requests at runtime.

## Consequences

- The player has an origin of its own. Browser storage is no longer shared
  with other sites of the account.
- Vercel can send custom HTTP headers. None are configured yet, so the CSP is
  still delivered as a `<meta>` tag and `frame-ancestors` is not set; adding
  headers in `vercel.json` is possible follow-up work.
- Changing the origin loses browser storage: saves and imported packs made
  under the old Pages origin are not carried over. Players can export saves
  as files before such a move; a future move of the domain has the same cost.
- Deployment depends on an external account (Vercel) and is not gated by
  CI; a failing CI run does not stop a deployment.

## Alternatives considered

- **Stay on GitHub Pages under `t11z.github.io/lexvm/`.** No external
  account, but the shared origin remains and the app would not sit under the
  maintainer's domain.
- **GitHub Pages with a custom domain.** Own origin, but no custom headers,
  and applications are meant to run on Vercel where the domain's DNS lives.
