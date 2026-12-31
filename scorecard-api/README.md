# Scorecard reader

A tiny Cloudflare Pages Function used by Cricket Match Fees to read who played from a public CricHeroes scorecard (browsers can't read CricHeroes data directly). It reads the CricHeroes scorecard JSON endpoint; the old HTML page now returns 403 to the Function.

- `GET /api/scorecard?url=<chshare.link or cricheroes.com scorecard link>`
- Stores nothing, has no private secrets, and only ever fetches CricHeroes / chshare.link.
- Cached 10 minutes per match; about 20 requests a minute per visitor.

The scorecard endpoint is not a documented public API and may change. If it stops returning players, the app still lets you tick players by hand.

Deploy your own copy: `npx wrangler pages deploy public --project-name <your-name>`, then set `SCORECARD_API` at the top of `app.js` and `connect-src` in `index.html`.

