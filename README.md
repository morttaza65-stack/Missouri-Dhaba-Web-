# Missouri Dhaba Website

A static, dependency-free informational website for Missouri Dhaba, a 24/7 Punjabi restaurant at 1391 Lawrence 2140, Sarcoxie, MO 64862.

## Structure

```
index.html      Page markup (all sections, SEO tags, structured data)
styles.css      Design system and responsive layout
script.js       Mobile menu, menu tabs, scroll effects
assets/
  logo.svg      Brand mark
  favicon.svg
  images/       Put real photos here (see below)
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

then visit http://localhost:8000.

## Adding photos

Photo slots currently show labelled placeholders. Drop JPG files into `assets/images/` with these names and they appear automatically:

- `hero.jpg` (wide, about 1920x1080)
- `about-1.jpg`, `about-2.jpg` (portrait, about 900x1200)
- `gallery-01.jpg` to `gallery-11.jpg` (about 1200px wide)

Gallery order: paneer tikka, fulka plate, dhaba seating, grocery corner, convenience store, rest area, games/relax stations, biryanis, parantha, drinks, samosa chat.

Compress images (aim for under 250 KB each) before uploading. Use only photos you own or have permission to use.

## Placeholders to replace

Search the code for `TODO` and `placeholder`:

- Google review link (`#review-link` in `index.html`)
- Facebook, Instagram and Google Business links
- Email address
- Open Graph image (optional, add a `og:image` meta tag)

Menu prices were supplied by the restaurant; update them directly in `index.html`.

## Deployment

The site is plain static files, so any static host works:

- **Netlify / Cloudflare Pages:** drag the project folder into the dashboard, or connect a Git repo. No build command; publish directory is the root.
- **GitHub Pages:** push to a repo, then Settings > Pages > deploy from the main branch root.
- **Traditional hosting:** upload all files to the web root over FTP/SFTP.

After deploying, point the domain to the host and confirm HTTPS is on.

## Future expansion

Sections are self-contained so later versions can add online ordering, reservations, an admin dashboard, menu management, live reviews and offers. The menu markup is structured per category to make a move to data-driven (JSON or CMS) menus straightforward.
