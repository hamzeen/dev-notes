# Dev Notes Search

## Task workflow

- Before implementation, briefly state the outcome, acceptance criteria, assumptions, scope, and verification plan.
- Get approval before editing application code, configuration, or generated data schemas. Proceed within an already approved plan.
- Ask before expanding scope, changing public URLs or generated JSON contracts, or adding dependencies.
- Match nearby code and keep edits focused. Avoid unrelated formatting, dependency updates, and generated file changes.
- Reproduce bugs first. For behavior changes, establish a failing check where practical, make the smallest fix, then repeat the check.

## Architecture

- This is a Next.js 16 App Router static export with React 19 and strict TypeScript. Keep note and category routes statically enumerable via `generateStaticParams`. Keep browser interactions in the existing client components.
- Reuse `SiteHeader`, the types and `categorySlug` in `app/types.ts`, and styles in `app/globals.css`. Use the generator’s `slugify` for section anchors.
- Preserve trailing slashes and the `/dev-notes` base path used when `GITHUB_ACTIONS=true`. Check links, hashes, and assets under that prefix when changing navigation.

## Content and search

- Put `.md` or `.mdx` files directly in `content/`. Follow existing front matter, use unique document slugs, and keep `###` headings unique after slugification within each note.
- `scripts/generate-search-index.mjs` parses front matter, renders Markdown with Marked and Shiki, and builds search data. Both extensions use the same Markdown renderer.
- Keep search result anchors aligned with full-document heading IDs. Triple-backtick code blocks are excluded from keyword extraction. Keep the keyword dictionary prototype-free so terms like `constructor` work.
- After content or generator edits, run `npm run generate:index`. Review and include resulting changes to the four tracked JSON files in `generated/`. Never edit them by hand.

## Development and verification

- Use Node.js >=22.13.0 and `npm ci` for a clean install. GitHub Pages CI uses Node 22.
- `npm run dev` and `npm run build` regenerate indexes before starting. Rerun `npm run generate:index` after editing notes during a running dev session.
- Run the most focused check first. Compare generated records for indexing changes and inspect affected notes in a browser for rendering changes.
- For search or navigation changes, check `/?q=…`, `/` to focus, arrow keys and Enter, the destination heading, and category links.
- For application changes, run `npx eslint .` and `npm run build`. The build fetches Google fonts and exports `out/`. Preview with `npx serve out`. There are no `start`, `lint`, or `test` npm scripts.
- Review `git status --short` and `git diff` for unintended changes, including regenerated JSON. Report exact commands and results, pre-existing failures, skipped checks, and environmental blockers. A successful build alone does not verify behavior.

## Version control and deployment

- Get explicit approval before committing, pushing, merging, deploying, or performing destructive operations. Limit each operation to the approved scope.
- A request to push the current task authorizes committing and pushing that task. A local commit request authorizes only the commit.
- Never force-push or bypass Git hooks. A push to `main` triggers GitHub Pages deployment. Confirm publication intent before pushing there. The Pages workflow also supports manual dispatch.
