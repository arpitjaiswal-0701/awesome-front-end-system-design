# Contributing

Thanks for helping grow this list of front end system design resources!

## Adding a resource

1. Make sure the resource is relevant to **front end system design** — useful for
   interview preparation or general learning.
2. Add it under the most appropriate existing section. If a new section is
   genuinely needed, keep the heading style consistent with the rest of the file.
3. Use the existing entry format:

   ```md
   - [Title](https://example.com)
   ```

   You may append a short `- description` or a `(Paid)` marker when it helps.
4. Avoid duplicates — search the README for the URL first.

## Quality checks

This repo has no application code, so our automated checks focus on the content
itself. They run automatically on every pull request:

- **Markdown lint** — formatting consistency, via
  [`markdownlint`](https://github.com/DavidAnson/markdownlint). Config lives in
  [`.markdownlint.json`](../.markdownlint.json).
- **Link check** — catches dead/broken links, via
  [`lychee`](https://github.com/lycheeverse/lychee). This also runs weekly to
  catch link rot over time.

Run them locally before opening a PR:

```sh
# Lint
npx markdownlint-cli2 "**/*.md"

# Link check (requires the lychee binary; see its install docs)
lychee "**/*.md"
```
