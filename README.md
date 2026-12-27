# Greyline Investigations website

Jekyll site, hosted on Netlify. Netlify builds it with the command in `netlify.toml`.

- **Add, remove or edit a service:** one file per service in `_services/`. `group` decides the homepage heading, `order` the position. The homepage, services page, footer and inquiry form update themselves. Set `published: false` to hide one. Group names and their one-line descriptions are in `_config.yml`.
- **Phone, email, company details:** `_config.yml`
- **Page wording:** `about/`, `services/`, `how-it-works/`, `methodology/`, `contact/` and `submit-inquiry/` (the form) each have an `index.html`
- **Old addresses that forward to new pages:** `netlify.toml`

Preview locally: `bundle exec jekyll serve`, then open http://localhost:4000
