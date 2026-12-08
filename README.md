# GRC

Tessera GRC: a clickable mock of a NIST-focused governance, risk and compliance app (CSF 2.0, SP 800-53 Rev 5, AI RMF). It is a static site in `public/` with no build step.

## Run locally

```sh
npm install
npm run dev        # http://localhost:8787
```

Or just open `public/index.html` in a browser.

## Deploy to Cloudflare

**Workers (recommended):** `npm run deploy` uses `wrangler.jsonc` to publish `public/` as static assets. Or connect this repo in the Cloudflare dashboard under Workers & Pages > Create > Import a repository; the deploy command is `npx wrangler deploy` and there is no build command.

**Pages:** connect the repo, set framework preset to None, leave the build command empty, and set the build output directory to `public`.

`public/_headers` adds basic security headers on either platform.
