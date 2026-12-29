# AGENTS.md

The website [bpm-crafters.dev](https://bpm-crafters.dev), built with VitePress. The pages are in `docs/`, the landing page and theme in `.vitepress/theme/`.

- **Verify gate:** `npm run build`
- **A new page** needs frontmatter with `title` and `description`, and an entry in `themeConfig.sidebar` in `.vitepress/config.ts`.
- **VitePress publishes every Markdown file** in the repository. Add files that are not pages, such as this one, to `srcExclude` in `.vitepress/config.ts`.
- **Publishing is a manual step:** run the `Release Docs` workflow after the merge.
