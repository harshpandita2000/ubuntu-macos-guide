# Make Ubuntu look like macOS

A beginner-friendly, self-contained guide for **Ubuntu 24.04 LTS (GNOME 46)**. It walks through the WhiteSur theme and icons, a macOS-style dock, login-screen theming, and optional extras such as cursors, fonts, Ulauncher, and a Firefox theme.

The site is a single static page. Open `index.html` in a browser, or deploy this repository as a static site. Vercel, GitHub Pages, and most other static hosts work with no build step — `index.html` sits at the repo root.

Wallpapers and the lock-screen image are in `images/`.

## Local preview

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## Deploy on Vercel

Import this repository in the Vercel dashboard. Use the **Other** framework preset and leave the output directory empty.
