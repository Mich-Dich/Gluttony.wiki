The launcher shows this wiki with its own Markdown reader, which knows a part of what GitHub knows. Pages written with that part look good in both places.

## What works

- Headings with `##` and `###` (the page's name is its title already, so skip `#`)
- One paragraph per line: write a paragraph without line breaks inside it
- Lists with `-`, one level deep
- Task lists with `- [ ]` and `- [x]`
- Quotes with `>`
- Code between lines of three backticks
- A rule: `---` on its own line
- **Bold**, *italic* and `code` inside a line (the launcher shows them as plain text)
- Links: `[text](Page-Name)` to another page (the launcher shows the text)

## Pictures

A picture goes on a line of its own. Keep the files in the wiki's `images/` folder, or link to the web (the launcher downloads and keeps a copy).

```
![What it shows](images/picture.png)
<img src="images/picture.png" width="760" alt="What it shows">
```

The second form sets the width; 760 is the width of the launcher's page column.

## What to avoid

- Tables: the launcher shows their lines as text
- Lists inside lists: they show as one level
- HTML other than `<img>`, and HTML comments
- Pictures inside a line of text
- Line breaks inside a paragraph: each line becomes a paragraph of its own

## Page names

The file name is the page name: `Getting-Started.md` is the page "Getting Started" on GitHub. The launcher's side bar opens `Roadmap`, `Showcase` and `Tools`; every other page is in the list on the left of the wiki pages.
