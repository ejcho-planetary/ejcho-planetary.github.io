# Eunjin Cho — academic website

The site uses Academic Pages and Jekyll. The navigation is defined in `_data/navigation.yml`; pages are in `_pages/`.

## Content

Review the approved public fields in the researcher's Obsidian source before editing this repository. Keep supporting documents and unpublished research in the source vault.

- Add publications to `_publications/` and presentations to `_talks/`. Use the existing fields and unique DOI or conference identifiers. Set `sort_date` to a quoted ISO date or year and `year` to a quoted four-digit year.
- Home and CV list the same publication collection as the main Publications page. Use comma-space separators for author names and add the site author’s publication name variants to `author.publication_names` in `_config.yml`.
- Set `author.avatar` in `_config.yml` to an approved filename under `images/` when a portrait is available.

## Local preview

With Ruby, Bundler and Node.js available, run:

```sh
bundle install
npm install
npm run build:js
bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

Open http://127.0.0.1:4000/. A production-style build can be checked with `JEKYLL_ENV=production bundle exec jekyll build`.
