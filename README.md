# My academic website — how to edit it

This site runs on GitHub Pages. You only edit plain text files; GitHub turns
them into the website automatically about 1–2 minutes after you push.

## Everyday workflow (GitHub Desktop)

1. Open the file you want to change (see the table below) in any text editor.
2. Save it.
3. In GitHub Desktop, write a short summary (e.g. "Add new paper"), click **Commit to main**, then **Push origin**.
4. Wait a minute or two and refresh your website.

## Which file do I edit?

| I want to…                                   | Edit this file                 |
|----------------------------------------------|--------------------------------|
| Change my bio / home page text               | `index.md`                     |
| Add a publication or working paper           | `_data/publications.yml`       |
| Add a course                                 | `_data/teaching.yml`           |
| Add a news item                              | `_data/news.yml`               |
| Add or change a project                      | `_data/projects.yml`           |
| Update my CV                                 | replace `files/CV.pdf` (same name) |
| Change my photo, email, or profile links     | `_config.yml`                  |
| Change the research or teaching intro text   | `research.md` / `teaching.md`  |
| Change the menu                              | `menu:` section in `_config.yml` |
| Change the accent colour                     | `--accent` at the top of `assets/style.css` |

Every file has notes at the top explaining what to change. Anything marked
**[EDIT]** is a placeholder.

## Rules that avoid broken pages

- In the `.yml` files, keep the indentation (spaces, never tabs) and keep text
  inside quotation marks. If your text contains a `"`, use `'` instead.
- The easiest way to add an entry is to copy an existing one and change it.
- Put PDFs in `files/` and images in `images/`.
- If the site doesn't update, open your repository on github.com and click the
  **Actions** tab: a red ✗ means the last change had a typo, usually in a `.yml`
  file. Click it to see which line.

## Formatting text in `.md` pages

- Blank line = new paragraph
- `**bold**`, `*italics*`
- Links: `[text shown](https://address.com)`
- Headings: `## Heading`
