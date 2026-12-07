# MAIA: test build

`maia.js` puts MAIA, Medad's staff assistant, inside a product page. It is a small script that loads the rest of MAIA from the `maia` folder next to it. This repository holds a **test build** for trying it out. It is not the production CDN, and the files can change at any time.

## The bot

A button in the corner of every page that opens MAIA in a small window:

```html
<script src="https://cdn.jsdelivr.net/gh/miraboureslan/maia-cdn-test/maia.js"></script>
<script>
    Maia.init({ url: 'https://<MAIA address>' })
</script>
```

## MAIA as a page

```html
<script src="https://cdn.jsdelivr.net/gh/miraboureslan/maia-cdn-test/maia.js"></script>

<!-- MAIA fills this element: give it a height -->
<maia-page style="height: 720px"></maia-page>

<script>
    const maia = Maia.initFull({ url: 'https://<MAIA address>' })
</script>
```

Your colours and font, optional: `theme: { primary: '#0079ca', background: '#ffffff', radius: 8, font: "'Cairo', sans-serif" }`. Your page loads the font; without `font`, MAIA uses its own Inter, which comes with its files.

To keep one exact build while you test, use its commit in the address: `https://cdn.jsdelivr.net/gh/miraboureslan/maia-cdn-test@<commit>/maia.js`.

## Before it works in your page

- MAIA's server allows your page's origin: Pulse's `CORS_ORIGINS`, with `CORS_ALLOW_CREDENTIALS=true`.
- Your page and MAIA share a parent domain (for example `learn.uni.edu.sa` and `maia.uni.edu.sa`), so MAIA's sign-in reaches your page.
- MAIA keeps who is signed in in your page's `localStorage` under names starting with `maia:` (`maia:user`, ...). It never touches your own entries or your page's cookies.
- If your page sends a Content-Security-Policy, it allows `https://cdn.jsdelivr.net` for scripts, connections and fonts. MAIA loads nothing from Google.

The full guide (options, events, colours and font) is in the Pulse repository, `packages/maia/src/embed/README.md`. The files are built there with `pnpm build:cdn` (in `packages/maia`), which writes `cdn/dist`: copy everything in it here.

## After a new build is pushed

The CDN keeps its copy for up to 12 hours. Clear it by opening https://purge.jsdelivr.net/gh/miraboureslan/maia-cdn-test/maia.js. Browsers may keep the previous file for up to 7 days: reload without the cache (Ctrl+Shift+R).
