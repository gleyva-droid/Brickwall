# Brickwall

**Brick by Brick.**

A private journaling wall. Every entry is a cartoon brick (up to 320 characters) on a wall you can pan and zoom. Your bricks are saved only on your own device, in the browser. Nothing is sent to a server.

## What's in here

| File | What it is |
| --- | --- |
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `support.html` | Help and FAQ |
| `privacy.html` | Privacy policy |
| `terms.html` | Terms of use |
| `licenses.html` | Open-source licenses |
| `brickwall-icon.png` | App and home-screen icon |
| `fonts/` | The Patrick Hand handwriting font (SIL Open Font License, see `fonts/OFL.txt`) |
| `vercel.json` | Vercel settings: security headers and font caching |

There is no build step and nothing to install. It's a plain static site.

## Put it on Vercel

1. Upload these files to a GitHub repository (the files themselves at the top level, not inside another folder).
2. On [vercel.com](https://vercel.com), choose **Add New → Project** and import that repository.
3. Leave the settings as they are: Framework Preset **Other**, no build command, output directory the repository root.
4. Click **Deploy**.

Every time you push a change to GitHub, Vercel publishes it automatically.

## Updating the app

Make changes to `index.html` (and the other pages if needed), then push to GitHub. When you ship a new version, bump `APP_VERSION` in `index.html` and add an entry to `RELEASES` so people see what changed.
