# Interactions — JS patterns and copy/export

Vanilla JS only, one `<script>` at the end of `<body>`. These are idioms, not a
framework — keep total JS small (most artifacts need 0–150 lines) and add
interactivity only where it serves the content.

## Structure

For anything stateful, hold state in plain objects/arrays and re-render from a
single `render()`; wire events once. Static documents with a tab or two can skip
all this and bind directly.

```js
(function () {
  "use strict";
  const state = { items: ITEMS, filter: null };
  const board = document.getElementById("board");

  function render() {
    board.innerHTML = state.items
      .filter(t => !state.filter || t.tag === state.filter)
      .map(cardHtml).join("");
  }

  function esc(s) {
    return s.replace(/[&<>"']/g, c => ({
      "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;", "'":"&#39;"
    }[c]));
  }
  // use esc() on every task-derived string placed into HTML

  render();
})();
```

Embed the data as a `const ITEMS = [...]` literal near the top of the script —
it doubles as the export source and keeps content separate from rendering.

## Tabs

```js
document.querySelectorAll("[data-tabs]").forEach(box => {
  const btns = box.querySelectorAll(".tabbar button");
  const panes = box.querySelectorAll(":scope > .pane");
  btns.forEach((b, i) => b.addEventListener("click", () => {
    btns.forEach(x => x.classList.remove("on"));
    panes.forEach(x => x.classList.remove("on"));
    b.classList.add("on"); panes[i].classList.add("on");
  }));
});
```

## Filter chips

Toggle a filter on/off; dim (don't remove) non-matching items so the user keeps
spatial context. Show a live count.

```js
document.querySelectorAll(".chip[data-tag]").forEach(chip => {
  chip.addEventListener("click", () => {
    state.filter = state.filter === chip.dataset.tag ? null : chip.dataset.tag;
    document.querySelectorAll(".chip[data-tag]").forEach(c =>
      c.classList.toggle("on", c.dataset.tag === state.filter));
    render();
  });
});
// in cardHtml: class="card${state.filter && t.tag !== state.filter ? " dim" : ""}"
// css: .card.dim { opacity:.35; }  .chip.on { background:var(--accent); color:#fff; }
```

## Drag and drop (kanban / reorder)

HTML5 DnD is enough for a throwaway tool. Cards get `draggable="true"` and an id;
columns accept drops. Update state on drop, then `render()`.

```js
let draggingId = null;
board.addEventListener("dragstart", e => {
  const card = e.target.closest(".card"); if (!card) return;
  draggingId = card.dataset.id;
  card.classList.add("dragging");           // css: .dragging { opacity:.4; }
  e.dataTransfer.effectAllowed = "move";
});
board.addEventListener("dragend", () => { draggingId = null; render(); });
board.addEventListener("dragover", e => {
  if (e.target.closest(".col")) e.preventDefault();   // required to allow drop
});
board.addEventListener("drop", e => {
  const col = e.target.closest(".col"); if (!col || !draggingId) return;
  e.preventDefault();
  state.items.find(t => t.id === draggingId).col = col.dataset.col;
  render();
});
```

For fine-grained ordering within a column, compare `e.clientY` against
`getBoundingClientRect()` midpoints of existing cards to pick the insert index.
If exact ordering doesn't matter to the task, skip it — bucket membership is
usually what the user needs.

## Sliders / tuners

Bind `input` events to CSS variables for instant feedback; reflect the value in
a mono label. Used for animation tuning, spacing/sizing exploration, parameter
picking. Always pair with copy-params export.

```js
document.querySelectorAll("input[type=range][data-var]").forEach(s => {
  const out = document.querySelector(`[data-out="${s.dataset.var}"]`);
  s.addEventListener("input", () => {
    document.documentElement.style.setProperty("--" + s.dataset.var, s.value + (s.dataset.unit || "px"));
    if (out) out.textContent = s.value + (s.dataset.unit || "px");
  });
});
```
```html
<label>duration <input type="range" data-var="dur" data-unit="ms" min="80" max="600" value="220">
  <span class="mono" data-out="dur">220ms</span></label>
```

## Live preview (prompt tuner pattern)

Editable template on one side, filled samples re-rendering on `input`. Use a
`<textarea>` (simpler and more robust than `contenteditable`). Highlight
`{{slots}}` in the rendered preview, not the editor.

```js
const ta = document.getElementById("tpl");
const SAMPLES = [{ customer_name: "Dana", tone: "brief" }, /* … */];
function renderPreviews() {
  document.getElementById("previews").innerHTML = SAMPLES.map(s => {
    let filled = esc(ta.value).replace(/\{\{(\w+)\}\}/g, (_, k) =>
      k in s ? `<mark>${esc(String(s[k]))}</mark>` : `<mark class="missing">{{${k}}}</mark>`);
    return `<div class="sample"><pre>${filled}</pre></div>`;
  }).join("");
  document.getElementById("count").textContent =
    ta.value.length + " chars · ~" + Math.ceil(ta.value.length / 4) + " tokens";
}
ta.addEventListener("input", renderPreviews); renderPreviews();
```

Flag unfilled slots visibly (`.missing { background:rgba(176,74,63,.2) }`) — the
artifact's job is to catch exactly that kind of mistake.

## Toggle with dependency check (config editor pattern)

When editing structured config, encode the constraints so the page warns
immediately — validation is the point of building an editor at all.

```js
function validate() {
  state.flags.forEach(f => {
    const dep = f.requires && state.flags.find(x => x.key === f.requires);
    f.warn = !!(f.on && dep && !dep.on);
  });
}
// render() shows f.warn as a .note with text: `requires ${f.requires}`
```

## Clickable SVG nodes

```js
const detail = document.getElementById("detail");
const INFO = { ci: "Runs lint + typecheck …", gate: "Branch protection rule …" };
document.querySelectorAll("svg .node[data-k]").forEach(n => {
  n.style.cursor = "pointer";
  n.addEventListener("click", () => {
    document.querySelectorAll("svg .node").forEach(x => x.classList.remove("sel"));
    n.classList.add("sel");                 // css: .sel rect { stroke:var(--accent); stroke-width:2; }
    detail.textContent = INFO[n.dataset.k];
  });
});
```

## Copy / export — required for any manipulating artifact

If the user can reorder, toggle, tune, edit, or filter, there must be a button
that turns the current state into text they can paste somewhere. Otherwise the
work is trapped in the page.

Build the string from **state** (not by scraping the DOM), write it with the
clipboard API, confirm visually:

```js
function copy(btn, text) {
  navigator.clipboard.writeText(text).then(() => {
    btn.classList.add("copied");
    const old = btn.textContent; btn.textContent = "Copied ✓";
    setTimeout(() => { btn.classList.remove("copied"); btn.textContent = old; }, 1500);
  });
}
// css: button.copied { background:var(--ok); border-color:var(--ok); color:#fff; }
```

Pick the export format by what the user does next:

- **Markdown** — going into a doc, issue, or chat. e.g. triage board:
  ```js
  const md = COLUMNS.map(c =>
    `## ${c.label}\n` + state.items.filter(t => t.col === c.key)
      .map(t => `- ${t.id}: ${t.title}`).join("\n")
  ).join("\n\n");
  ```
- **Prompt text** — pasted back to the agent. Export raw text plus chosen
  parameters: `Animation params: duration=220ms ease=cubic-bezier(.2,.8,.2,1)`.
- **Diff of changes** — config edits. Compare against an `initial` snapshot taken
  at load: `lines.push((f.on ? "+ " : "- ") + f.key)` for changed keys only.
- **JSON/CSV** — feeding a tool or spreadsheet. `JSON.stringify(state.items, null, 2)`.

Two exports are fine (e.g. "Copy as Markdown" + "Copy JSON") — more is clutter.

Note: `navigator.clipboard` requires the page to be focused and works on
`file://` in modern browsers; no fallback needed for a local artifact.
