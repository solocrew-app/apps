# SoloCrew apps

Live at https://solocrew-app.github.io/apps/

Public site for the free SoloCrew apps: Travel plans and Treatment Plan.
Plain HTML and CSS, no build step and no tracking. Screens show invented sample data only.

- `index.html`: the apps, the crew, privacy promises and questions
- `privacy.html`: what this site and the apps do with data
- `assets/`: app screens with sample data, role pictures and self-hosted fonts (Inter and Space Grotesk, SIL Open Font License, see `assets/fonts/`)

The download pages and APK files live in each app's own repository. This site only links to them.

If Treatment Plan is ever unavailable, add `data-treatment="soon"` to `<body>`: it shows "Coming soon" instead of its download button.

The site has `noindex` on purpose: it is shared by link only for now.

Hosting: GitHub Pages from the `main` branch, root folder.
