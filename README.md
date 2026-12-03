# For Merrisa

One file, `index.html`. No build step. The only dependency is three.js, loaded from cdnjs.

## Look at it locally

    cd mochi-flowers && python3 -m http.server 4190
    open http://localhost:4190

## Get a shareable link

Any static host works. Pick one:

- Netlify Drop: drag this folder onto https://app.netlify.com/drop. Sign in to keep the link.
- Vercel: `npx vercel --prod` from this folder.
- Cloudflare Pages or GitHub Pages: upload `index.html` as the site root.

The page sets `noindex`, so search engines will skip it.

## Notes

- Sound starts on the first tap and is generated in the browser (no audio files). The speaker button mutes it.
- Add `?debug` to the address to get `window.__mochi` for testing (skip ahead, poke a flower, trigger a wish).
