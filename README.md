# James Wolfe portfolio site

Plain HTML and CSS, hosted free on GitHub Pages. No build step.

## Files

```
index.html                  Home: intro, about, education, projects, experience, skills, contact
projects/vu18-muffler.html  VU18 muffler (in progress)
projects/vu17-muffler.html  VU17 muffler (completed)
404.html                    "Page not found" (uses /-rooted paths on purpose)
assets/css/styles.css       All styling. Colors and fonts are variables at the top.
assets/img/                 Resized, metadata-free photos + favicon.svg
assets/James-Wolfe-Resume.pdf  Web copy of the résumé (phone number removed)
Media/                      Original photos, kept out of git by .gitignore
```

## Publish it (first time, about 20 minutes)

1. Sign up at github.com with a professional username (e.g. `jameswolfe` or `james-wolfe-mtk`). Verify your email.
2. **Settings → Emails**: tick **Keep my email addresses private** and **Block command line pushes that expose my email**.
3. Click **+ → New repository**. Name it exactly `james-wolfemtk.github.io`, set **Public**, tick **Add a README file**, create it.
4. Install [GitHub Desktop](https://desktop.github.com/) and sign in. Under its Git settings, pick your `…@users.noreply.github.com` email.
5. **File → Clone repository** → pick `james-wolfemtk.github.io`. Put it somewhere NOT synced by OneDrive/iCloud/Google Drive.
6. Copy everything from this `portfolio/` folder into that cloned folder (including the hidden `.gitignore`). It's fine to replace the README.
7. Search all files for `USERNAME` and replace it with your GitHub username (it's in the `og:` lines at the top of each page).
8. In GitHub Desktop, look over the file list (nothing from `Media/` should appear), type "Add portfolio site", click **Commit to main**, then **Push origin**.
9. On github.com: repository **Settings → Pages → Source: Deploy from a branch → main → / (root) → Save**.
10. A minute or two later it's live at `https://<username>.github.io`. The **Actions** tab shows a green check when it worked.

Preview locally before each push: VS Code's **Live Server** extension, or `python -m http.server 8080 --bind 127.0.0.1` in the site folder and open http://localhost:8080.

## Before you share the link

- Search for `To write`, `To confirm`, `Photo` and `TODO`. Every one is a spot only you can fill: your own words, your own photos, your own numbers.
- Replace each `<div class="photo-slot">…</div>` with a real image, for example:
  ```html
  <img src="assets/img/vu17-muffler-1280.jpg"
       srcset="assets/img/vu17-muffler-640.jpg 640w, assets/img/vu17-muffler-1280.jpg 1280w"
       sizes="(min-width: 1120px) 600px, 100vw"
       width="1280" height="853" loading="lazy"
       alt="One sentence describing what's in the photo">
  ```
  (On project pages, use `../assets/img/…`. Leave `loading="lazy"` off the top image.)
- Make each photo with `magick Media/x.jpg -auto-orient -strip -resize 1280x -quality 82 assets/img/x-1280.jpg` (and again at 640). `-strip` removes GPS location.
- Make `assets/img/og-image.jpg` (1200 × 630), your best shot, for LinkedIn previews.
- Ask the team before posting CAD, data or sponsor material, and before naming people in photos.
- Add "Powertrain Lead" (with dates) to your résumé, since the site uses that title and they must match.
- Check the site on your phone, then run the link through LinkedIn's Post Inspector.

## Upkeep rules

- The header and footer are copied on every page. Change a nav link? Change it on every page.
- After editing `styles.css`, bump `?v=1` to `?v=2` on its `<link>` in every page.
- Résumé is the source of truth. When it changes: export a web copy without phone number or street address, check the PDF's Author shows your name, save it over `assets/James-Wolfe-Resume.pdf` with the same name, then make Skills, Education and Experience here match (same order).
- New photos: originals in `Media/`, resized copies in `assets/img/`, lowercase-hyphen names.
- Write your own project text. Use "projected" for simulated results and footnote anything preliminary.

## Design rules (keep it from looking generic)

"Test bench" look: paper background, Villanova navy, one heat-orange accent, perforated-tube dividers. Fonts: Big Shoulders Display (headings), IBM Plex Sans (body). Avoid: tiny all-caps labels over headings, decorative section numbers, middle-dot lists, gradient or two-tone names, arrows on every button, scroll-in animations, emoji icons, and big stat walls on the homepage.
