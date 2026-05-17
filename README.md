# Code Terminal

Typewriter terminal that replays a script line by line. Great for in-page product demos. Drop-in, vanilla JS, no framework.

```
C:\code\code-terminal\
├── index.html      ← the whole thing
└── README.md       ← you are here
```

No build step. No npm. No framework. Open `index.html` in a browser.

## Features

- **macOS window chrome** — three traffic-light dots and a monospace title.
- **Character-by-character typewriter** — speed configurable in characters-per-second (cps).
- **Realistic blinking cursor** — CSS keyframe, pauses while hovered.
- **Pause-on-hover** — hover the terminal to halt the run; leave to resume.
- **Replay button** — top-right of the chrome, restarts from the top.
- **Per-line styling** — `command` / `comment` / `success` / `error` / `accent` colors via the `kind` field.
- **Optional prompt prefix** rendered in iris (e.g. `$ ` before commands).
- **Per-line `after` pause** so the script can breathe on important beats.
- **Day / night themes** — palette flips via a `.night` class on `<body>`. Toggle persists to `localStorage`; first load respects `prefers-color-scheme`.
- **IntersectionObserver kickoff** — first run starts when the terminal scrolls into view, so the animation isn't already over by the time the user gets there.
- **Live-tunable knobs** — speed and line-pause sliders for development.

## Quick start

```powershell
# Just open it
start C:\code\code-terminal\index.html
```

Or serve it (any static server works):

```powershell
cd C:\code\code-terminal
python -m http.server 8080
# then visit http://localhost:8080
```

## Anatomy

```html
<div id="term" class="term"
     role="img" aria-label="Animated terminal replay"
     data-cps="55"          <!-- characters per second -->
     data-line-pause="220"> <!-- ms pause after each line -->
  <div class="term-chrome">
    <span class="term-dot r"></span>
    <span class="term-dot y"></span>
    <span class="term-dot g"></span>
    <span class="term-title">tw@totallywild — zsh</span>
    <button class="term-replay" id="term-replay">↻ replay</button>
  </div>
  <pre class="term-body" id="term-body" aria-live="polite"></pre>
</div>
```

The `<pre>` body is empty in markup — the script fills it character by character at runtime.

## Authoring the script

Edit the `SCRIPT` array in the inline `<script>`. Each entry is:

```js
{
  text:    'Engineer 1 writing auth service... 14 files.',
  kind:    'accent',     // 'command' | 'comment' | 'success' | 'error' | 'accent'
  prompt:  '$ ',         // optional, prepended in iris (typically '$ ' for commands)
  after:   220,          // optional, extra ms pause after this line finishes
}
```

| `kind`    | Day color   | Night color | Use for                                  |
| --------- | ----------- | ----------- | ---------------------------------------- |
| `command` | `#0F0F0F`   | `#FFFFFF`   | User-typed commands                      |
| `comment` | `#8A8A8A`   | `#A1A1A1`   | Status lines, metadata (italic)          |
| `accent`  | `#6E5CCC`   | `#9B8EE8`   | Iris highlight for important steps       |
| `success` | `#16A34A`   | `#4ADE80`   | Tests pass, deploy live, all-green       |
| `error`   | `#DC2626`   | `#F87171`   | Failures, warnings                       |

## Themes

Two themes ship out of the box, both keyed on the **Totally Wild Iris** accent (`#6E5CCC` day / `#9B8EE8` night):

- **day** — `#F7F7F7` terminal bg with `#F0F0F0` chrome bar; near-black text.
- **night** — `#1A1A1A` terminal bg with `#2E2E2E` chrome bar; white text.

All colours are CSS custom properties (`--term-bg`, `--term-fg`, `--term-accent`, `--term-success`, etc.) — swap them to match your brand without touching the layout.

## Live-tunable knobs

The two sliders in the bottom-right corner write to `data-cps` and `data-line-pause` on the `.term` element. The typewriter re-reads them every character, so changes feel instant.

| Slider | Attribute | Default | Range |
| --- | --- | --- | --- |
| Speed | `data-cps` | `55` | `10` – `120` characters/sec |
| Line pause | `data-line-pause` | `220` | `0` – `800` ms |

**Delete the `.knobs` element and the `bind(...)` block in the script for production** — the values bake into the `data-*` attributes you set on `.term`.

## Drop it into your page

Three things to copy from `index.html`:

1. **The `.term` markup** (the whole `<div id="term" ...>` block).
2. **The CSS rules** under "THE TEMPLATE" plus the colour custom properties at the top.
3. **The inline `<script>`** (or the typewriter portion of it — skip the theme toggle / knobs blocks if you don't need them).

If you already manage themes elsewhere, just toggle the `.night` class on `<body>` from your existing theme manager — the terminal CSS reads tokens that flip automatically.

## React / Vue / etc.

Mount the markup in a component, run the typewriter inside `componentDidMount` / `useEffect` / `onMounted`, and call your cleanup to cancel the run on unmount (the script uses a `cancelled` flag + `runId` counter for that — keep the same pattern).

## Browser support

Modern evergreen browsers (Chrome / Edge / Firefox / Safari). Uses:

- `IntersectionObserver` (with a fallback to immediate start)
- `requestAnimationFrame`
- CSS custom properties
- `pointerenter` / `pointerleave` events
- `localStorage`
- `matchMedia('(prefers-color-scheme: dark)')`

No IE support.

## Customization recipes

**Brand colour swap** — replace `--term-accent` and `--term-success` per theme:

```css
:root {
  --term-accent:  #EC4899;  /* pink-500 */
  --term-success: #14B8A6;  /* teal-500 */
}
```

**Auto-start, no IntersectionObserver** — remove the `IntersectionObserver` block at the bottom of the script and call `start()` directly.

**Loop forever** — at the end of `run()`, call `setTimeout(() => start(), 2000)`. Or wire the replay button to fire automatically when the run completes.

**Multiple terminals on one page** — refactor the script to take `term` and `body` as arguments and call it once per terminal. The `runId` pattern means each instance manages its own cancellation.

**Hide the replay button** — `display: none` on `.term-replay`.

**Different chrome** — swap the three dots for your own header markup (a tab strip, a fake browser address bar, etc.). The typewriter doesn't care what's above `.term-body`.

## Compared to the line-by-line reveal on totallywild.ai

The Home page on totallywild.ai uses a simpler component that reveals one whole line every ~400 ms — no per-character typewriter, no cursor blink, no pause-on-hover, no replay. This template is the richer engine, with the same TW script as the default demo content. Fork it, drop it into a hero, swap the script for your own.
