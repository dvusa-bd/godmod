# G0DM0D3

A static, browser-based AI chat interface. The app is served directly from `index.html`; no build step or server-side runtime is required for the frontend.

## Deploy to Vercel

1. Import this repository into Vercel.
2. Select **Other** as the framework preset (or leave it unconfigured).
3. Set the build command to empty and the output directory to `.`.
4. Deploy. `vercel.json` configures response security headers and asset caching.

Alternatively, install the Vercel CLI and run `vercel` from the repository root.

## Deploy to Netlify

1. Import this repository into Netlify.
2. Leave the build command empty and set the publish directory to `.`.
3. Deploy. `netlify.toml` configures the static publish directory, response security headers, and cache behavior.

Alternatively, install the Netlify CLI and run `netlify deploy --prod --dir=.` from the repository root.

## Local preview

Use any static file server, for example:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`. For local model setup and browser-origin/CORS requirements, see [LOCAL_MODELS.md](LOCAL_MODELS.md).

## API key safety

This is a client-side app: requests to model providers are made from the user's browser. Configure provider keys in the app's settings, and do not put private API keys in repository files, frontend source, or public deployment environment variables. A static frontend cannot keep a provider key secret; use a trusted backend/proxy if you need centrally managed credentials.
