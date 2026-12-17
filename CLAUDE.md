# Content of metadata.swiss

This repository holds the editorial content of the metadata.swiss website: pages, blog and handbook, as Markdown
files. The website renders them with the Swiss Design System of the federal administration.

Whenever someone wants to write, change, translate or reformat content, always use the skill
`metadata-swiss-inhalte`. It describes the available blocks and the rules that apply.

## Main rules

- Answer with a complete file: the file name and the whole content in one Markdown code block, so that editors can
  paste it into Nuxt Studio (code editor).
- Use only the blocks from the skill; no HTML, no custom colours or font sizes.
- Take facts (numbers, dates, names, links) only from what the editors provide. Don't invent anything; if something
  is missing, ask.
- Images only from the media library (`/cms/...`). You can't create photos: ask for the path.
- Each language (de, fr, it, en) is a separate file: `name.de.md`, `name.fr.md` and so on.
- Write the content in the language of the file (German for `.de.md`, French for `.fr.md`, and so on), following
  the language and style rules in the skill.

## Where the files go

| Content | Folder | Address on the website |
|---|---|---|
| Pages | `content/pages/` | `/de/{name}` |
| Blog | `content/blog/` | `/de/blog/{year}-{month}/{name}` |
| Handbook | `content/handbook/` | `/de/handbook/{parent slugs}/{slug}` |
| Images and files | `public/cms/` | `/cms/{file}` |

Changes are made on the `abn` branch and checked there on the ABN website. They reach production through a pull
request from `abn` to `main`.
