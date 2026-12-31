# website

Source for [junaid.foo](https://junaid.foo) — a Hugo site.

## Working in this repo

Published posts and drafts live in `content/posts/`. Use one Markdown file per post; agents can manage
research, notes, source links, prose, and metadata directly in that file. Posts with assets use one
`index.md` in a page bundle. See [`AGENTS.md`](AGENTS.md) for writing and publication guidance.

Install [Task](https://taskfile.dev/docs/installation) to run the commands in `Taskfile.yml`.
Run `task` to list available tasks.

Useful commands:

```sh
task theme
task dev
task build
task format
```

Start a post with `hugo new content posts/a-lowercase-slug.md`. New posts default to `draft: true`.
Preview drafts with `hugo server --buildDrafts`; `task dev` and `task build` exclude them.
Keep working notes in the draft, remove them before publication, and set `draft: false` only with
Junaid's explicit approval. A draft is excluded from the site, not hidden from repository readers.

Post contents stay fixed in the left margin at widths of at least 85rem, starting level
with the post title. On narrower screens, they remain inline and collapsible.

Posts with their own images use a page bundle: `content/posts/<slug>/index.md`, with assets beside it.
The `working-notes-diagram` shortcode accepts `desktop`, `mobile`, `alt`, and `caption` parameters.
Asset paths resolve within the page bundle first, then under `assets/` for shared diagrams.
Use separate narrow-screen SVGs when scaling the desktop composition would make labels unreadable.
Keep each diagram shortcode on one line, preceded by `<!-- prettier-ignore -->`; Prettier can
otherwise split its closing delimiter into invalid Hugo syntax.

## Why this exists

I'm not trying to build a brand. I'm not trying to sell anything. I'm just trying to write.

I own the domain, I control the content and the distribution, and if I want to write a 3000-word
essay about fountain pens or why most engineers are just code monkeys, I can do that without some
algorithm deciding whether it's "engaging" enough.

This repository contains posts about whatever I'm thinking about. Technical deep-dives. Rants about
the industry. Stories from internships. Thoughts on tools and workflows.

I really don't want to be a content-generating NPC.

Real vulnerable thoughts, not LinkedIn-optimized personal brand garbage.

In 20 years, X might be dead, Medium might pivot to become something else, but I'll still be here
trying to write and make sense of the world and my industry.

This domain, these files, this markdown - they'll still work in any browser on any device. That's
the beauty of the files on the web: it's built on open standards, not platform lock-in.

Static sites are punk rock. Platforms are corporate rock.
