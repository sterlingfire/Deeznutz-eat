# Deez Nutz VIP

A static site with no build step. Upload this folder as it is.

```
index.html        the page
hero.gif          main asset (480x853, 15 fps, about 5.5 MB)
og.jpg            1200x630 preview image for link shares
favicon.svg       browser tab icon
fonts/            self-hosted Anton, Permanent Marker, Space Grotesk (no Google calls)
_headers          caching and security headers (used by Netlify and Cloudflare Pages)
```

## Deploy (choose one)

- **Netlify:** drag the folder onto https://app.netlify.com/drop
- **Cloudflare Pages:** Workers & Pages → Create → Pages → Upload assets → pick the folder
- **Vercel:** run `npx vercel deploy --prod` inside the folder
- **GitHub Pages:** push the files to a repo, then go to Settings → Pages → Deploy from branch (root)

Vercel and GitHub Pages ignore `_headers`, and the site still works without it.

## After deploying

Link previews on iMessage, Slack and X need an absolute image URL. Once you have
a domain, change both `og.jpg` references in `index.html` to
`https://YOUR-DOMAIN/og.jpg` and add `<meta property="og:url" content="https://YOUR-DOMAIN/">`.

## Swapping the GIF

Replace `hero.gif`, keeping a 9:16 portrait shape. The cache is set to one day,
so visitors get the new GIF within 24 hours.
