# SoloCrew apps

Public site for the free SoloCrew apps: Travel plans and Treatment Plan.
Plain HTML and CSS, no build step and no tracking. Screens show invented sample data only.

- `index.html`: the apps, the crew, privacy promises and questions
- `privacy.html`: what this site and the apps do with data
- `assets/`: app screens with sample data, role pictures and self-hosted fonts (Inter and Space Grotesk, SIL Open Font License, see `assets/fonts/`)

The download pages and APK files live in each app's own repository. This site only links to them.

While Treatment Plan is not public, `<body data-treatment="soon">` shows "Coming soon" instead of its download button. Remove the attribute on launch day.

The site has `noindex` on purpose: it is shared by link only for now.

Hosting: GitHub Pages from the `main` branch, root folder.
