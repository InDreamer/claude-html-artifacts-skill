---
name: html-artifacts
description: Create a single-file, self-contained HTML artifact (inline CSS/JS/SVG, no CDN) when dense information is flattened by linear text. Use for comparing options/tradeoffs, PR or code review, code walkthroughs, architecture/flow diagrams, reports, slide decks, explainers, implementation plans, roadmaps, triage boards, lightweight editors, or prompt tuning — whenever spatial layout, side-by-side comparison, selective navigation, or interactive manipulation with copy/export would clearly beat Markdown. Not for short answers or versioned source-of-truth docs.
---

# HTML Artifacts

An artifact is a **throwaway interface purpose-built for one piece of content**: a
reading surface, a review surface, or a tiny editor. It is not a product page, not
a website, and not a replacement for Markdown. Build it when re-spatializing
flattened information genuinely helps; skip it otherwise.

## When it pays off

HTML wins when the reader needs to do one of these, and linear text forces them to
scroll and hold things in their head instead:

- **Compare** — options, designs, prompts, configs side by side instead of serially.
- **See structure** — architecture, data flow, timelines, dependencies, spatially.
- **Navigate selectively** — a long report or plan with tabs, a sticky TOC,
  collapsed detail that expands on demand.
- **Manipulate and take away** — reorder, toggle, tune, annotate, then export the
  result back into the conversation or a tool.

Stay with Markdown / plain text when: the content is short; it will be versioned,
diffed, or hand-edited; another tool consumes it; or the user asked for Markdown.
When in doubt, ask — generating HTML takes longer and is noisy to diff.

## Choosing the shape

Decide the artifact's job first: **read once**, **review and respond**, or
**manipulate and export**. Then pick a starting shape:

| Scenario | Skeleton | Typical pieces | Export |
|---|---|---|---|
| Option / tradeoff comparison | card grid or matrix | comparison cards, tradeoff table, "recommended" state | table as Markdown |
| PR / code review | main + sticky sidebar | diff rows, margin annotations, severity dots, file list | findings as Markdown |
| Code walkthrough / explainer | single column, TOC if long | code blocks, callouts, collapsibles, small flowchart | — |
| Architecture / flow sketch | single column | SVG flowchart, layer grid | — |
| Report / status / incident | single column | header meta, timeline, matrix, progress | — |
| Slide deck / explainer | scroll-snap deck | full-height slides, big numbers, one idea per slide | — |
| Implementation plan / roadmap | single column or sidebar | step indicator, phase panels, risk callouts | plan as Markdown |
| Triage board | toolbar + board | kanban columns, drag-drop, filter chips | Markdown or JSON |
| Lightweight editor | toolbar + list/form | editable rows, toggles, validation hints | diff or JSON |
| Prompt tuner / comparison | two-pane | editable template, live-filled previews, counters | prompt text |

Shapes compose: a plan can embed a flowchart; a review can end with a decision
matrix. Pick one primary skeleton, borrow pieces freely.

## Building it

1. **Read `references/fragments.md`** — design-language defaults, page skeletons,
   and component fragments (cards, diffs, code, callouts, timelines, SVG diagrams).
   If the artifact is interactive, also read `references/interactions.md` — JS
   structure, drag-drop, live preview, filtering, and the copy/export pattern.
2. **Compose, don't transplant.** Fragments are starting points: combine, restyle,
   simplify, or invent in the same visual language. The layout should be derived
   from the content's actual structure, not the other way around.
3. **Use real content.** Pull actual code, diffs, data, and filenames from the
   task. Invent data only when none exists, and label it as illustrative. No
   lorem ipsum, no placeholder counts.
4. **Keep it self-contained.** One `.html` file; all CSS in one `<style>`, all JS
   in one `<script>`, SVG inline. System font stacks. No CDN, no external fonts,
   no network calls — it must work offline via double-click.
5. **If it manipulates, it must export.** Any artifact with editing, filtering,
   sorting, tuning, or reordering needs a copy/export button, or the user's work
   is trapped in the page. Match format to the user's next action: Markdown for
   docs/issues, prompt text to paste back into the agent, JSON/CSV for tools,
   diff for config or code changes.
6. **Verify, then deliver.** Check: no external references, JS runs without
   console errors, readable at laptop width (~1280px) and narrower. Write the file
   to the working directory with a descriptive name (`pr-4821-review.html`, not
   `artifact.html`), state the path, and offer to open it (`open <file>` on macOS).

## Rules

- One file, zero dependencies, works offline. Always.
- Throwaway interface, not product chrome: no fake navbars, logos, hero sections,
  or footers. Density and clarity over polish. The content is the brand.
- The default palette in `fragments.md` is a starting point, not a requirement.
  Restyle when the content calls for it (e.g. dark theme for code-heavy reviews);
  keep whatever you choose internally consistent, with one accent color.
- Keep prose as real selectable text — never render paragraphs inside SVG or images.
- Include a small provenance line in the header (date, repo/branch/PR, source) so
  the file still makes sense when found a week later.
- Escape any task-derived strings interpolated into `innerHTML`.
