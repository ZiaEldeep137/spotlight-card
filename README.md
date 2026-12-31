# Spotlight Hover Card

A dark card with a soft blue spotlight that follows your mouse inside the card, built with HTML, CSS, and JavaScript.

## How it works

1. JavaScript listens for `mousemove` on each card.
2. It calculates the cursor position relative to the card with `getBoundingClientRect()`.
3. It stores that position in the CSS variables `--x` and `--y`.
4. The `.card::before` layer covers the card with a `radial-gradient` centered at `var(--x) var(--y)`, hidden by default with `opacity: 0`.
5. On `.card:hover::before` the gradient fades in, so the light appears exactly where the mouse is.
6. The card content uses `position: relative` so the text stays above the gradient.

## Run it

Open `index.html` in your browser, or serve the folder with any static server:

```bash
npx serve .
```

Then move your mouse over the cards and watch the spotlight follow.
