# Wanjin Lu · Academic website

This Jekyll site is served at **https://isaacvibe.github.io/wjlu/** using GitHub Pages from `master`. Its theme is based on [Academic Pages](https://github.com/academicpages/academicpages.github.io).

## Where to edit

- Homepage and research summaries: `_pages/about.md`.
- Sidebar and site metadata: `_config.yml`. Main navigation: `_data/navigation.yml`.
- Publications: add one Markdown file in `_publications/`. Use `manuscripts` for journal articles or `preprints` for public preprints. Keep the permalink stable and use the title styling of an existing entry.
- Talks: add one Markdown file in `_talks/` with the event date, type, venue, location, and official link. Future event dates are supported. Publications and talks appear automatically on the Markdown CV.
- CV: edit `_pages/cv.md`. Replace `files/CV_wjlu.pdf` only when a new PDF is ready. The two formats are maintained independently.

## Preview and publish

GitHub Pages is configured to **Deploy from a branch** (`master`, `/`). Its built-in `pages build and deployment` workflow builds and publishes this site. Do not enable a second Pages deploy workflow alongside it.

Run `bundle install` and `bundle exec jekyll serve` from the repository root; open `http://localhost:4000/wjlu/`. Edit source files, not `_site/`.

Keep `url` set to the domain **without** `/wjlu` and `baseurl` set to `/wjlu`. Use Liquid’s `relative_url` filter or the existing `base_path` include for internal links. Do not hard-code a second project prefix.

After publishing, check the GitHub Pages deployment, the homepage, publication and talk listings, the CV download, and the sitemap. The offline generators in `markdown_generator/` and the talk-map tools are not part of the published site. Never put service credentials into browser scripts or page source.
