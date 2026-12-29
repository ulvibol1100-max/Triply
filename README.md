# Triply

## Cloudflare Workers

This Next.js app uses the OpenNext Cloudflare adapter.

- Build for Cloudflare: `npm run cf:build`
- Preview locally in the Workers runtime: `npm run preview`
- Build and deploy from a signed-in terminal: `npm run deploy`

The Wrangler configuration lives at `cloudflare/wrangler.jsonc`.

For Cloudflare Workers Builds, use `npm run cf:build` as the build command and `npx wrangler deploy --config cloudflare/wrangler.jsonc` as the deploy command. Connect the `main` branch to the Worker named `triply`.
