# Fragments — design language, skeletons, components

Starting points, not prescriptions. Every fragment names its use case, core
structure, and natural variants. Combine, restyle, simplify, or replace freely —
derive the layout from the content's structure. Class names are suggestions.

## Design-language defaults

A warm, calm, paper-like reading surface. Works for most artifacts; swap the
palette when content calls for something else (keep it internally consistent,
one accent).

```css
:root {
  --bg:     #FAF9F5;  /* page — warm ivory */
  --panel:  #FFFFFF;  /* cards, panels */
  --ink:    #141413;  /* primary text */
  --ink-2:  #3D3D3A;  /* secondary text */
  --muted:  #87867F;  /* captions, labels */
  --line:   #D1CFC5;  /* borders */
  --soft:   #F0EEE6;  /* hairlines, inline-code bg, subtle fills */
  --accent: #D97757;  /* the ONE saturated color: links, active, emphasis */
  --ok:     #788C5D;  /* success/positive only */
  --bad:    #B04A3F;  /* danger/negative only */
  --serif: ui-serif, Georgia, "Times New Roman", serif;
  --sans:  system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --mono:  ui-monospace, "SF Mono", Menlo, Monaco, Consolas, monospace;
}
* { box-sizing: border-box; }
body {
  margin: 0; background: var(--bg); color: var(--ink);
  font-family: var(--sans); font-size: 15px; line-height: 1.55;
  -webkit-font-smoothing: antialiased;
}
```

Conventions that make a page feel coherent:

- **Type roles**: serif (weight 500, `letter-spacing:-0.01em`) for headings and
  display numbers; sans for body; mono uppercase 11–12px `letter-spacing:0.08em`
  color `--muted` for eyebrows/labels/metadata. Don't mix roles.
- **Surfaces**: panels are `--panel` + `1.5px solid var(--line)` +
  `border-radius:12px` + `padding:20–24px`. Separation by border + warm bg
  contrast, not drop shadows.
- **Restraint**: `--accent` is the only saturated color in normal use; `--ok` and
  `--bad` only for genuine semantic states. Spacing on a 4px grid.
- **Dark variant** (good for code-heavy reviews): bg `#141413`, panel `#1E1E1C`,
  ink `#E8E6DE`, line `#3D3D3A`, muted `#87867F` — same accent, same rules.

Header block (every artifact — title plus provenance):

```html
<header>
  <div class="eyebrow">PR Review · repo/branch · 2026-06-10</div>
  <h1>Streaming backpressure changes</h1>
  <p class="sub">One-line framing of what this artifact is for.</p>
</header>
```
```css
.eyebrow { font-family:var(--mono); font-size:12px; letter-spacing:.1em;
  text-transform:uppercase; color:var(--muted);
  display:flex; align-items:center; gap:10px; }
.eyebrow::before { content:""; width:24px; height:1.5px; background:var(--accent); }
h1 { font-family:var(--serif); font-weight:500; font-size:34px;
  letter-spacing:-0.01em; margin:8px 0; }
.sub { color:var(--muted); max-width:640px; }
```

## Page skeletons

**Single column** — reports, plans, walkthroughs, explainers. The default.

```html
<body><div class="wrap"> <header>…</header> <section>…</section>… </div></body>
```
```css
.wrap { max-width: 860px; margin: 0 auto; padding: 48px 32px 96px; }
```
Variants: widen to ~1120px for tables/grids; add an in-page TOC list at top when
there are >5 sections.

**Main + sticky sidebar** — reviews and long documents where files/sections/verdict
should stay visible while scrolling.

```html
<div class="wrap layout">
  <main>…</main>
  <aside class="side">…file list / TOC / verdict / legend…</aside>
</div>
```
```css
.layout { display:grid; grid-template-columns: 1fr 260px; gap:40px; }
.side { position:sticky; top:24px; align-self:start; font-size:13.5px; }
@media (max-width: 960px) { .layout { grid-template-columns:1fr; } .side { position:static; } }
```

**Toolbar + workspace** — boards and editors: sticky action bar (filters, counts,
export button) above the working area.

```html
<div class="toolbar"><span class="count">24 items</span> <button class="chip">bug</button> … <button id="export">Copy as Markdown</button></div>
<div class="board">…columns or rows…</div>
```
```css
.toolbar { position:sticky; top:0; z-index:5; display:flex; gap:8px; align-items:center;
  padding:12px 0; background:var(--bg); border-bottom:1.5px solid var(--line); }
.toolbar #export { margin-left:auto; }
.board { display:grid; grid-template-columns:repeat(4,1fr); gap:16px; padding-top:20px; }
```

**Scroll-snap deck** — slides/presentations. One idea per slide, big serif
statements, display numbers; a fixed `n / total` indicator helps.

```css
html { scroll-snap-type: y mandatory; }
.slide { min-height:100vh; scroll-snap-align:start; display:flex;
  align-items:center; justify-content:center; padding:48px; }
.slide-inner { max-width: 780px; }
```

**Two-pane** — editor + live preview (prompt tuners, template editors). Input
left, rendered output right; stack below ~960px.

```css
.panes { display:grid; grid-template-columns: 1fr 1fr; gap:24px; align-items:start; }
```

## Components

**Comparison card grid** — N options side by side. Equal-height cards, mono label
+ title + body + tradeoff line. Variants: add a `recommended` class
(accent border + tag) for your pick; make whole cards clickable to expand; 2×3
grid for six design directions.

```html
<div class="grid">
  <article class="card recommended">
    <div class="tag">Option B · recommended</div>
    <h3>Queue per tenant</h3>
    <p>…what it is…</p>
    <p class="tradeoff"><b>Costs:</b> more infra; <b>Buys:</b> isolation.</p>
  </article>…
</div>
```
```css
.grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(280px,1fr)); gap:16px; }
.card { background:var(--panel); border:1.5px solid var(--line); border-radius:12px; padding:20px; }
.card.recommended { border-color:var(--accent); }
.card .tag { font-family:var(--mono); font-size:11px; text-transform:uppercase;
  letter-spacing:.08em; color:var(--muted); margin-bottom:8px; }
.card.recommended .tag { color:var(--accent); }
.tradeoff { font-size:13.5px; color:var(--ink-2); border-top:1px solid var(--soft);
  padding-top:10px; margin-top:12px; }
```

**Tradeoff matrix** — criteria × options table. Sticky header row; mark winners
per row with `--ok`, losers with `--bad`, or use dots (●●○) for ordinal scores.

```css
table { border-collapse:collapse; width:100%; font-size:14px; }
th, td { text-align:left; padding:10px 14px; border-bottom:1px solid var(--soft); }
th { font-family:var(--mono); font-size:11px; text-transform:uppercase;
  letter-spacing:.08em; color:var(--muted); position:sticky; top:0; background:var(--bg); }
td.win { color:var(--ok); font-weight:600; }
```

**Pill / status chip** — statuses, severities, file types, counts.

```html
<span class="pill">in review</span>
```
```css
.pill { display:inline-flex; align-items:center; gap:6px; font-family:var(--mono);
  font-size:11px; padding:2px 9px; border-radius:999px;
  background:var(--soft); color:var(--ink-2); }
```
Variant — severity dot (review findings, risk levels):
```html
<span class="pill"><span class="dot" style="background:var(--bad)"></span>high</span>
```
```css
.dot { width:8px; height:8px; border-radius:50%; }
```

**Code block** — dark panel even on light pages (good contrast, reads as "code").
Highlight by hand with 3–4 span classes only where it aids reading; don't ship a
highlighting library. Add a mono filename caption above. Escape `<`, `>`, `&`.

```html
<div class="codehead">src/stream/backpressure.ts</div>
<pre class="code"><span class="kw">const</span> <span class="fn">drain</span> = <span class="kw">async</span> () =&gt; { <span class="cm">// waits for highWaterMark</span>
  …</pre>
```
```css
.codehead { font-family:var(--mono); font-size:11px; color:var(--muted); margin-bottom:6px; }
.code { background:#141413; color:#E8E6DE; border-radius:12px; padding:18px 20px;
  font-family:var(--mono); font-size:12.5px; line-height:1.65; overflow-x:auto; }
.code .kw { color:#D97757; } .code .str { color:#9DB17C; }
.code .cm { color:#87867F; } .code .fn { color:#C9B98A; }
```

**Diff rows** — grid rows, tinted backgrounds, line numbers in the gutter.
Variants: two-gutter (old/new line numbers); collapse unchanged hunks inside
`<details>`; pair with margin annotations (below).

```html
<div class="diff">
  <div class="row ctx"><span class="ln">41</span><span class="mk"> </span><code>function drain() {</code></div>
  <div class="row del"><span class="ln">42</span><span class="mk">−</span><code>  buffer.flush();</code></div>
  <div class="row add"><span class="ln">42</span><span class="mk">+</span><code>  await buffer.flush();</code></div>
</div>
```
```css
.diff { font-family:var(--mono); font-size:12.5px; line-height:1.6;
  border:1.5px solid var(--line); border-radius:12px; overflow:hidden; background:var(--panel); }
.diff .row { display:grid; grid-template-columns:48px 20px 1fr; padding:0 8px; }
.diff .ln { color:var(--muted); text-align:right; padding-right:10px; user-select:none; }
.diff .add { background:rgba(120,140,93,.14); } .diff .add .mk { color:var(--ok); }
.diff .del { background:rgba(176,74,63,.12); }  .diff .del .mk { color:var(--bad); }
```

**Margin annotation / callout** — reviewer notes attached to code or prose;
also standalone gotcha/warning/decision boxes. Color the border by kind
(accent = note, `--bad` = problem, `--ok` = praise).

```html
<aside class="note">
  <span class="pill"><span class="dot" style="background:var(--bad)"></span>blocking</span>
  <p>Flush is now async but callers at <code>pump.ts:88</code> don't await it.</p>
</aside>
```
```css
.note { border-left:3px solid var(--accent); background:var(--panel);
  border-radius:0 10px 10px 0; padding:12px 16px; margin:10px 0; font-size:13.5px; }
```

**Collapsible** — native `<details>`, no JS. For long code, secondary detail,
per-file sections in a review. `open` by default for important ones.

```html
<details class="fold" open>
  <summary>src/stream/pump.ts · 3 findings</summary>
  …content…
</details>
```
```css
.fold summary { cursor:pointer; list-style:none; display:flex; gap:8px;
  align-items:center; padding:10px 0; font-weight:600; }
.fold summary::before { content:"▸"; color:var(--muted); transition:transform .15s; }
.fold[open] > summary::before { transform:rotate(90deg); }
```

**Tabs** — alternatives occupying the same slot (before/after, per-language,
per-option detail). Needs the small JS in `interactions.md`. Don't use tabs to
hide content that should be compared side by side — that's the card grid's job.

```html
<div class="tabs" data-tabs>
  <div class="tabbar"><button class="on">Before</button><button>After</button></div>
  <div class="pane on">…</div><div class="pane">…</div>
</div>
```
```css
.tabbar { display:flex; gap:4px; border-bottom:1.5px solid var(--line); }
.tabbar button { font:inherit; font-size:13.5px; background:none; border:none;
  padding:8px 14px; cursor:pointer; color:var(--muted);
  border-bottom:2px solid transparent; margin-bottom:-1.5px; }
.tabbar button.on { color:var(--ink); border-bottom-color:var(--accent); }
.tabs .pane { display:none; padding-top:16px; } .tabs .pane.on { display:block; }
```

**Timeline** — incidents, project history, rollout phases. Vertical line +
dots + mono timestamps. Variant: color dots by event kind.

```html
<ol class="tl">
  <li><span class="when">14:02</span><b>Alerts fire</b> — p99 latency 4× baseline.</li>…
</ol>
```
```css
.tl { list-style:none; margin:0; padding:0 0 0 20px; border-left:1.5px solid var(--line); }
.tl li { position:relative; padding:0 0 18px 18px; }
.tl li::before { content:""; position:absolute; left:-25.5px; top:6px; width:9px;
  height:9px; border-radius:50%; background:var(--accent);
  border:2px solid var(--bg); }
.tl .when { font-family:var(--mono); font-size:11.5px; color:var(--muted);
  display:block; margin-bottom:2px; }
```

**Step / phase indicator** — plans and roadmaps. Numbered panels with status
pills; phases as `<details>` when long. Variant: horizontal stepper strip for
≤5 stages.

```html
<section class="step">
  <div class="step-head"><span class="n">1</span><h3>Schema migration</h3>
    <span class="pill">~2 days</span></div>
  <p>…scope, risks, exit criteria…</p>
</section>
```
```css
.step { background:var(--panel); border:1.5px solid var(--line);
  border-radius:12px; padding:20px; margin-bottom:14px; }
.step-head { display:flex; align-items:center; gap:12px; }
.step .n { width:26px; height:26px; border-radius:50%; background:var(--accent);
  color:#fff; display:grid; place-items:center; font-family:var(--mono); font-size:13px; }
.step h3 { margin:0; flex:1; font-family:var(--serif); font-weight:500; }
```

**Stat row** — big display numbers for reports (counts, durations, deltas).

```html
<div class="stats">
  <div class="stat"><div class="num">38%</div><div class="lbl">p99 reduction</div></div>…
</div>
```
```css
.stats { display:grid; grid-template-columns:repeat(auto-fit,minmax(140px,1fr)); gap:14px; }
.stat { background:var(--panel); border:1.5px solid var(--line); border-radius:12px;
  padding:16px 18px; }
.stat .num { font-family:var(--serif); font-size:30px; }
.stat .lbl { font-family:var(--mono); font-size:11px; text-transform:uppercase;
  letter-spacing:.08em; color:var(--muted); }
```

**Progress bar** — completion in plans/status reports.

```html
<div class="track"><div class="fill" style="width:62%"></div></div>
```
```css
.track { height:5px; background:var(--soft); border-radius:3px; overflow:hidden; }
.fill { height:100%; background:var(--accent); }
```

## SVG diagrams

For flowcharts, architecture sketches, sequence/state diagrams. Inline `<svg>`
with a `viewBox`, manual coordinates, `<marker>` arrowheads, CSS-styled nodes.
Layout tips: plan a rough coordinate grid first (e.g. rows every 80px, columns
every 200px); rect nodes for steps, diamond (`<path>`) for decisions; label
every edge that isn't obvious; tint node fills with rgba of semantic colors.
Keep diagrams under ~15 nodes — split bigger ones. Real prose stays in HTML;
SVG text is for short labels only.

```html
<svg viewBox="0 0 620 300" style="width:100%; max-width:620px; display:block; margin:0 auto;">
  <defs>
    <marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M0,0 L10,5 L0,10 z" fill="#87867F"/>
    </marker>
  </defs>
  <g class="node"><rect x="210" y="20" width="200" height="46" rx="8"/>
    <text x="310" y="48">request received</text></g>
  <path class="edge" d="M310,66 L310,110" marker-end="url(#arr)"/>
  <g class="node gate"><path d="M310,110 L364,148 L310,186 L256,148 Z"/>
    <text x="310" y="153">cache hit?</text></g>
  <path class="edge yes" d="M364,148 H470 V230" marker-end="url(#arr)"/>
  <text class="elbl" x="420" y="140">yes</text>
</svg>
```
```css
svg .node rect, svg .node path { fill:var(--panel); stroke:var(--line); stroke-width:1.5; }
svg .node.ok rect { fill:rgba(120,140,93,.12); stroke:var(--ok); }
svg .node.bad rect { fill:rgba(176,74,63,.10); stroke:var(--bad); }
svg .node text { font-family:var(--mono); font-size:12px; fill:var(--ink-2);
  text-anchor:middle; }
svg .edge { stroke:var(--muted); stroke-width:1.5; fill:none; }
svg .edge.yes { stroke:var(--ok); } svg .edge.no { stroke:var(--bad); stroke-dasharray:4 4; }
svg .elbl { font-family:var(--mono); font-size:11px; fill:var(--muted); }
```

Variant — clickable nodes: give nodes `data-k` attributes and toggle a detail
panel beside the SVG on click (wiring in `interactions.md`).
