# Han Xu — personal website

https://thu-xuhan.github.io

Built with the [Academic Pages](https://github.com/academicpages/academicpages.github.io) Jekyll template (MIT), deployed with GitHub Actions (`.github/workflows/jekyll.yml`).

- About / homepage: `_pages/about.md`
- Publications: `_publications/` (grouped by `publication_category` in `_config.yml`)
- Notes: `_posts/` (grouped on `/blog/` by `category`: note, note-中文版, research-project, research-project-中文版)
- Site settings and sidebar: `_config.yml`; header menu: `_data/navigation.yml`

Local preview:

```
bundle install
npx uglify-js assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js
bundle exec jekyll serve
```
