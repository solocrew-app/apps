# SoloCrew apps

Live at https://solocrew-app.github.io/apps/

Public site for the free SoloCrew apps: Travel plans and Treatment Plan.
Plain HTML and CSS, no build step and no tracking. Screens show invented sample data only.

- `index.html`: the apps, the crew, privacy promises and questions
- `privacy.html`: what this site and the apps do with data
- `release-notes/<app>/`: a "What's new" page per public app, in plain words, newest first. The apps link here from Settings › About (Travel plans from 1.12.0, Treatment Plan from its next version).
- `assets/`: app screens with sample data, role pictures and self-hosted fonts (Inter and Space Grotesk, SIL Open Font License, see `assets/fonts/`)

The download pages and APK files live in each app's own repository. This site only links to them.

If Treatment Plan is ever unavailable, add `data-treatment="soon"` to `<body>`: it shows "Coming soon" instead of its download button.

The site has `noindex` on purpose: it is shared by link only for now.

Hosting: GitHub Pages from the `main` branch, root folder.

## Release notes

Every release of a public app gets a plain-language note (what is new, changed or fixed; no code, file names, security IDs or private data; screenshots with sample data only). The notes are written in the team's project files, one file per app, newest first. An entry dated "not published yet" stays off the site. When the app version is published, its date is filled in and the site is regenerated, so the note goes live together with the app.
