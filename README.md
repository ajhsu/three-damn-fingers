# Three Damn Fingers: public site

The official website of Three Damn Fingers, https://threedamnfingers.com/, and its privacy
policy. Cloudflare hosts it as static files on Workers, the current form of Cloudflare Pages.

- `public`: the site. Cloudflare serves this folder.
  - `index.html`: the one page. Its pictures are HTML and SVG: a file window that three fingertips
    drag, drawings of the three gestures, two windows of the app, and the touchpad settings of
    Windows. CSS runs the drag four times and stops at its end. When Windows asks for less motion,
    only the end shows.
  - `privacy.html`: the privacy policy, at https://threedamnfingers.com/privacy.
  - `404.html`: the page for a missing address.
  - `style.css`: the styles of all pages, for the light and the dark theme of the system.
  - `icon.svg`: the app icon. `badge.svg`: the official Microsoft Store badge, unchanged.
  - `og.png`: the picture for link previews, a screenshot of 1200 x 630 pixels that shows the parts
    of the first Store banner of the Glacier design with a larger headline and the trails of this
    site.
  - `track.js`: cookieless first-party script that posts anonymous page, click, scroll, and section
    counts to `/e`.
  - `_headers`: the security headers, allowing only `/track.js` and Cloudflare's Web Analytics
    beacon.
- The design is Glacier, from `docs/design/rebrand` in the repository of the app. It uses the fonts
  of the system, and no photos. The security headers block styles and scripts inside the HTML, so
  all styles are in `style.css`.
- `src/worker.js`: handles `POST /e` and writes anonymous event counts to Cloudflare Workers
  Analytics Engine (`site_events`). Static files continue to be served directly by Cloudflare
  Static Assets.
- `wrangler.jsonc`: the Worker `threedamnfingers`. It serves `public` on threedamnfingers.com,
  with no workers.dev address.
- `www`: the Worker `threedamnfingers-www`. It redirects www.threedamnfingers.com to
  threedamnfingers.com, because static files cannot redirect by host name.
- `index.html` and `privacy.html` at the top: redirects for the old GitHub Pages addresses,
  https://ajhsu.github.io/three-damn-fingers/. Until the Store listing names the new domain,
  its privacy link goes there.

## Deploy

Wrangler, the Cloudflare command-line tool, deploys each Worker and connects its domain. Cloudflare
makes the DNS records and the certificates:

```powershell
npx wrangler login
npx wrangler deploy
cd www
npx wrangler deploy
```

On Windows on ARM64, Wrangler needs the x64 package of workerd to start, even though a deploy
does not run it. Install it with `npm install @cloudflare/workerd-windows-64 --force`, at the
version of the `workerd` package next to it.
