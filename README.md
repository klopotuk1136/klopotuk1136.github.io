# klopotuk1136.github.io

A minimal Jekyll blog with Markdown and LaTeX (MathJax). GitHub Pages builds it
automatically on every push to `main`; there is no build step to run yourself.

## Writing a post

Add a file to `_posts/` named `YYYY-MM-DD-title.md`:

```markdown
---
title: "My post"
tags: [math, notes]   # optional
---

Text in **Markdown**, with math like $a^2 + b^2 = c^2$.

$$
\int_0^1 x^2\,dx = \frac{1}{3}
$$
```

Push it, and it shows up at the top of the home page within a minute or two.
Posts dated in the future are not published until that date.

Drafts can go in `_drafts/` (no date in the file name); they only appear in a
local preview started with `--drafts`.

## Math

| Write                           | Get                                   |
|---------------------------------|---------------------------------------|
| `$x^2$` or `$$x^2$$` mid-sentence | inline math                         |
| `$$ ... $$` as its own paragraph | a displayed equation                 |
| `\begin{aligned} ... \end{aligned}` inside `$$` | multi-line aligned equations |
| `\tag{1}`                        | an equation number                   |

Markdown runs before MathJax, so inside **single** `$...$` it can eat
characters: `\\`, `\{`, `*`, `_` and `|` may be altered. Anything inside
`$$...$$` is left alone, so use double dollars whenever an inline formula has
those characters. To show a literal dollar sign, write `\\$`.

Custom LaTeX macros (like `\R` for $\mathbb{R}$) are defined in
`_includes/mathjax.html`. Add `math: false` to a page's front matter to skip
loading MathJax there.

## Files

| Path                     | What it is                                   |
|--------------------------|----------------------------------------------|
| `_config.yml`            | Site title, author, description, URL         |
| `_posts/`                | Your posts                                   |
| `about.md`               | The About page                               |
| `index.html`             | Home page: the list of posts                 |
| `_layouts/`              | Page templates (`default`, `post`, `page`)   |
| `_includes/mathjax.html` | MathJax settings and macros                  |
| `assets/css/style.css`   | All styling (light and dark)                 |

The site also gets an RSS feed at `/feed.xml`.

## Preview locally (optional)

With Docker, from this folder:

```powershell
docker run --rm -it -p 4000:4000 -v "${PWD}:/srv" -w /srv ruby:3.3 bash -c "bundle install && bundle exec jekyll serve --host 0.0.0.0 --drafts --force_polling"
```

Or with Ruby installed: `bundle install`, then `bundle exec jekyll serve`.
Then open <http://localhost:4000>.
