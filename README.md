# Greyline Investigations website

Jekyll site, hosted on Netlify. Netlify builds it with the command in `netlify.toml`.

- **Add, remove or edit a service:** one file per service in `_services/`. `group` decides the homepage heading, `order` the position. The homepage, footer and contact form update themselves. Set `published: false` to hide one. Group names and their one-line descriptions are in `_config.yml`.
- **Phone, email, company details:** `_config.yml`
- **Name and credentials on the About page:** `_data/principal.yml`
- **Old addresses that forward to new pages:** `netlify.toml`

Preview locally: `bundle exec jekyll serve`, then open http://localhost:4000
