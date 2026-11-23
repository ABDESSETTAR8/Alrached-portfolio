# الأستاذ راشد محمد — مدرسة الراشد المتفوق للتعليم والتكوين

Portfolio and course-registration site for Prof. Rached Mohammed (math teacher & AI engineer).

**Live site:** https://abdessettar8.github.io/alrached-portfolio/

## Editing the site

Everything is in a single file, `index.html`. Most content lives in the `SITE_CONFIG` block near the top of `<body>`:

- `name`, `titles`, `headline`, `description`, `school` — the text shown on the page
- `logo`, `profilePhoto`, `aboutPhoto` — images in `assets/`
- `contactPhone` — phone shown in the footer and used for WhatsApp
- `social` — Instagram, Facebook, Telegram, WhatsApp group and YouTube links
- `notify` — where registration requests are sent (WhatsApp number / email)

Course images are in `assets/courses/`.

## Publishing

The site is served by GitHub Pages from the `main` branch (root folder). Any commit pushed to `main` goes live within a minute or two.

If you change the site address (e.g. a custom domain), also update the links in the `<head>` of `index.html` (`og:url`, `og:image`, `canonical`), `robots.txt` and `sitemap.xml`.
