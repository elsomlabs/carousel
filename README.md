# Foldworld

A carousel pop-up book in six chapters: a single-page three.js site.

- `public/` is the whole site: `index.html`, the Workbench wall image (`walls-workbench.jpg`) and the ninja model (`ninja.glb`). The other textures and prop atlases load from their hosted URLs.
- `wrangler.jsonc` deploys `public/` as a static-assets Worker named `green-mountain-8ab9` on Cloudflare.

Once the Worker is connected to this repo (Cloudflare dashboard, Worker, Settings, Builds, Connect), every push to `main` redeploys the site.
