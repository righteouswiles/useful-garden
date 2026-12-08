# The Useful Garden

A static Astro landing page introducing Clara Vale and three topics: emergency preparedness, natural remedies, and self-sufficiency.

## Local development

Use the Node version in `.node-version`.

```sh
npm ci
npm run dev
npm run build
npm run preview
```

## Clara’s photo

Save the approved portrait as `public/images/clara-vale.webp` and rebuild. The homepage uses the portrait when present and otherwise displays a rosemary photograph. Adjust `.hero-photo.portrait img` in `src/styles/home.css` as needed to frame Clara. Use a portrait around 1100 px wide and strip any private metadata before publishing.

## Cloudflare Workers

This site uses static assets, so it does not need an Astro adapter or a runtime Worker script. For a CLI deploy, authenticate Wrangler to the intended Cloudflare account, then run `npm run deploy`. To connect the repository instead, use Cloudflare dashboard → **Workers & Pages** → **Create application** → **GitHub**, select `righteouswiles/useful-garden`, set production branch to `main`, build command to `npm run build` and deploy command to `npx wrangler deploy`. Wrangler reads the output directory from `wrangler.jsonc`.

After verifying the `workers.dev` URL, use the Worker’s **Settings → Domains & Routes → Add → Custom Domain** to attach `theusefulgarden.com`. Check for a conflicting parking or redirect record first and leave unrelated records (especially mail) in place.

## Photography

- [Rosemary](https://unsplash.com/photos/green-rosemary-plant-R8Ct7Macnus) by Vincent Foret, Unsplash.
- [Raised beds](https://unsplash.com/photos/raised-garden-beds-with-young-plants-and-mulch-jNjVRmmcWps) by Duc Van, Unsplash.
