# Ten Sparks

A self-contained New Year greeting experience: scratch the opening card, solve **10 different puzzles**, collect a spark after each solve, and unlock a personalized **Happy New Year** reveal.

**Play now:** https://pcerca.github.io/ten-sparks/

## Personalize it

Add `to` and `from` to the link:

```text
https://pcerca.github.io/ten-sparks/?to=Alex&from=Sam
```

The finale becomes **Happy New Year, Alex!** with **— Sam** beneath it.

- Use `%20` for spaces, e.g. `?to=Alex%20Smith&from=Sam`.
- Leave out `from` to hide the signature line.
- With no parameters, the finale simply reads **Happy New Year!**

## The 10 puzzles

1. **First Light** — scratch the frost to reveal a 3-digit code
2. **Odd Ember** — 3 rounds of spot-the-odd-ornament
3. **Memory Lights** — repeat increasingly long light sequences
4. **Unscramble** — build two New Year words from scrambled letters
5. **Equation Ember** — solve symbol equations with operator precedence
6. **Pattern Portal** — 2 rounds of 3×3 matrix reasoning
7. **Lights Out** — flip plus-shapes to light all sixteen bulbs
8. **The Shuffle** — track the star through faster gift-box swaps
9. **Cipher Lock** — deduce a 3-digit code from five clues
10. **Midnight Rings** — line up the linked symbol rings for the finale

## How it plays

- **Challenging but fair:** 2 hints per puzzle (nudges, not answers). Skip unlocks after 3 misses; skipped puzzles still collect their spark.
- For **Lights Out** and **Midnight Rings**, each Reset counts as a miss, and Skip also unlocks after 75 seconds.
- Works with mouse, touch, and keyboard (number keys, Backspace, and Enter work on keypad puzzles).
- Sound can be muted from the top-right button.
- `prefers-reduced-motion` turns zoom animations into quick fades.
- Responsive from small phones to desktop.

## Tech

- Everything lives in `index.html` — HTML, CSS, inline SVG, and vanilla JavaScript.
- No libraries, build step, network requests, or external assets.
- Works offline: download `index.html` and open it in a browser.
- Hosted with GitHub Pages from the `main` branch.
