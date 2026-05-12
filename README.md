# CSS Animation Lessons

A handful of small, self-contained HTML files that teach CSS transitions, transforms, and keyframes — with live sliders so you can tweak values and watch what happens.

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## What's inside

| # | Lesson | What it covers |
|---|--------|----------------|
| 1 | Transition basics | The single line that turns instant changes into smooth ones. |
| 2 | Timing functions | Compare linear, ease, ease-in, ease-out, bouncy, and stepped — racing side by side. |
| 3 | Transforms & multi-property | Lift, scale, tilt, and shadow at the same time. |
| 4 | `@keyframes` & `animation` | Pulse, spin, and bounce — animations that run on their own. |
| 5 | Real-world patterns | Loading spinner, fade-up on load, and a staggered list reveal. |
| 6 | `:focus` and `:active` | Build a button that feels real — keyboard ring, press-and-hold, snappy release. |

Each lesson has:

- A **live demo** with sliders to tweak duration, easing, scale, color, etc.
- A **"How to build this" walkthrough** — numbered steps with the exact HTML and CSS.
- **Editor-style code blocks** with syntax highlighting.
- A **comment block at the top of the source** that explains the concept in detail. Open the `.html` files in your editor while browsing — the source comments are part of the lesson.

## Stack

Plain HTML and CSS. No build step, no framework, no JavaScript libraries. The sliders use inline `oninput` to update CSS custom properties — that's the whole runtime.
