# Website

The server site and wiki, made with Astro. It has a page for each origin, the custom
enchantments, server features, compatibility notes, tutorials and a changelog, plus a Ctrl+K search.

To use it for your own server, change the name, addresses and Discord link in `src/data/site.ts`,
and the domain in `astro.config.mjs`.

```bash
cd website
npm ci
npm run dev     # local preview
npm run build   # static files in dist/
```
