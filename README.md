# Prerender Cloudflare worker (deprecated)

> **This repository is deprecated and no longer maintained.** Use [prerender/cloudflare](https://github.com/prerender/cloudflare) instead.

If your site runs a worker copied from this repository, replace it with [`worker.js`](https://github.com/prerender/cloudflare/blob/main/worker.js) from the new repository and follow the [setup steps](https://github.com/prerender/cloudflare#setup) there.

Two things differ from this worker:

- Your Prerender token goes in the `PRERENDER_TOKEN` environment variable, not in the code.
- There is no `PRERENDERED_DOMAINS` list. The worker handles every hostname that its Cloudflare routes cover.
