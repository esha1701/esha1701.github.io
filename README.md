# Esha Manchanda's website

This is the editable source for Esha's Jekyll website. The preview is published
at <https://esha1701.github.io/esha-site-preview/>. Jekyll turns the Markdown
files into the HTML that visitors see.

## Publish a new essay

1. Copy `_posts/_template.md`.
2. Rename the copy to `YYYY-MM-DD-short-title.md`.
3. Fill in the title, description, and categories at the top.
4. Write the essay below the second `---` using Markdown.
5. Commit and push the file to `main`. GitHub Actions builds and publishes it.

The generated `_site` folder and the deployed HTML should never be edited by
hand.

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```

Then open <http://127.0.0.1:4000>.
