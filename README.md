# Meridian

**Notes on AI governance, auditability and analytics.**

→ Read it at **[meridian-gov.github.io](https://meridian-gov.github.io/)**

A meridian is a reference line: something fixed to measure against.
Meridian is a blog about building those lines for AI and data systems,
so that they can be governed, audited and measured with evidence instead of good intentions.

## What you'll find

- **Governance**: frameworks, regulation and policy, and how they turn into concrete controls.
- **Auditability**: logging, lineage and documentation that hold up under review.
- **Analytics**: metrics and monitoring that show whether AI systems behave as intended.

## Follow along

- Website: <https://meridian-gov.github.io/>
- RSS / Atom feed: <https://meridian-gov.github.io/feed.xml>

## Feedback

Spotted an error, a broken link or something worth discussing?
[Open an issue](https://github.com/meridian-gov/meridian-gov.github.io/issues). Corrections are welcome.

## About this repository

This repository holds the source of the site.
It is built with [Jekyll](https://jekyllrb.com/) using a custom, dependency-free theme,
and published by [GitHub Pages](https://pages.github.com/).
Pages ship with inlined CSS, system fonts and no render-blocking requests.

```
_posts/            articles (Markdown, one file per post; set `topic` and `description`)
_data/             topics, reference frameworks and navigation
_layouts/          home, post, page and topic templates
_includes/         header, footer, cards, consent banner, analytics, styles (css/main.scss)
journal/ topics/ reference-lines/   section pages
assets/            icons and social sharing image
tools/brand/       sources used to render the PNG brand assets
```

To preview locally (needs Ruby and Bundler):

```sh
bundle install
bundle exec jekyll serve
# open http://localhost:4000/
```

## License

- **Articles and pages**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Reuse them freely with credit. See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
- **Code and configuration**: [MIT](LICENSE).
