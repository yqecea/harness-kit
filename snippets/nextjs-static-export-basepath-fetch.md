# Next.js static export on a subpath: manual fetch() misses basePath silently

Bug class: a Next.js static export (output: "export") deployed under a subpath (GitHub Pages project sites, CDN mounts). `basePath` config rewrites asset URLs Next knows about. It does not touch manual `fetch()` calls.

`fetch("/data/sample.json")` in such an app hits the domain root, not the subpath. On GitHub Pages that returns the 404 HTML page with a 200-looking fetch in some setups. Your parser then "works" on HTML and fails in confusing ways far from the cause.

Symptoms: works locally (dev has no basePath), broken in production only, no build error, no console error beyond parse failures downstream.

Fix: expose the base path at build time and prefix manual fetches.

```ts
// next.config.ts
const basePath = process.env.GITHUB_PAGES === "true" ? "/your-subpath" : undefined;
if (basePath) process.env.NEXT_PUBLIC_BASE_PATH = basePath;

export default { output: "export", basePath };

// in app code
const BASE = process.env.NEXT_PUBLIC_BASE_PATH ?? "";
fetch(`${BASE}/data/sample.json`);
```

Verification that actually catches this class: after every deploy, click the primary user path in production. Builds and tests cannot see a wrong runtime URL.
