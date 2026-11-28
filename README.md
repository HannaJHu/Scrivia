# Scrivia website backup

A working copy of scrivia.health, saved on November 28, 2026 before the domain runs out.

The site is two static pages, the homepage (`index.html`) and the clinical dashboard demo (`dashboard.html`). Neither needs a server or a database. The fonts and the style sheet are saved in `assets`, so nothing loads from outside except the YouTube demo video.

## What is in this repo

- **index.html, dashboard.html, assets** are the site itself. This is what Vercel hosts.
- **vercel.json** turns on clean addresses, so `/dashboard` works like it did on scrivia.health.
- **archive/original-source** holds the two pages exactly as scrivia.health sent them, byte for byte.
- **archive/screenshots** has pictures of every page and view.
- **.vercelignore** keeps the archive folder and this file off the public site.

## Tested on November 28, 2026

Every link, button, form, view and the AI scribe were tested in a browser. The copy behaves exactly like the live site. The page scripts are unchanged; only the font and style links in the page head were swapped for local files.

## Hosting on Vercel

Import this repo in Vercel (Add New, then Project) and keep every setting as it is: no framework, no build command. Vercel gives it a free `.vercel.app` address with https, which the AI scribe's microphone needs.
