# Think and Grow Rich — Interactive Summary

A single-page, self-contained HTML site that summarizes *Think and Grow Rich* by Napoleon Hill, with a couple of small interactive pieces built in for engagement and review.

## File

- `think-and-grow-rich.html` — the entire site (HTML, CSS, and JavaScript in one file, no build step, no dependencies except Google Fonts). Just double-click it or open it in any browser.

## What's inside

**Hero**
One-sentence framing of the book plus its "formula": Clear Goals + Belief + Consistent Action + Persistence + Learning = Greater Chance of Success. A hand-drawn candle icon serves as the page's signature visual.

**The Thirteen Steps**
Each of Hill's core principles (Desire, Faith, Autosuggestion, Specialized Knowledge, Imagination, Organized Planning, Decision, Persistence, Master Mind, The Mystery of Emotional Transmutation, The Subconscious Mind, The Brain, The Sixth Sense) is a flip card. Click or tap a card, or focus it and press Enter/Space, to reveal a one-line explanation.

**Kindle Your Burning Desire (mini game)**
A checklist of the book's ten one-line lessons. Checking items off fills a gauge and updates a caption, ending in a "Chief Aim Achieved" stamp once all ten are checked. Progress resets if you uncheck items — nothing is saved between visits (no local storage is used).

**Memorable Quotes**
An auto-advancing carousel of five quotes from the book. Clicking a dot pauses the auto-advance and jumps to that quote.

**Important Keywords**
A cloud of the book's recurring vocabulary (Definite Purpose, Burning Desire, Faith, Persistence, etc.) shown as simple tags.

**The Book in One Sentence**
A pull-quote banner summarizing the whole book in a single line.

**A note on the science**
A short, honest caveat that ideas like autosuggestion and the "sixth sense" are motivational rather than scientifically established, and that the best-supported takeaways are goal-setting, planning, skill-building, persistence, and consistent action.

## Light / dark mode

A toggle in the top-right corner ("Dim the lamp" / "Blow out the lamp") switches between a warm cream "aged paper" theme and a dark "candlelit study" theme. The choice is not saved between sessions — it resets to light mode each time the page loads.

## Tech notes

- No frameworks — plain HTML/CSS/JS.
- Fonts: Fraunces (display), Source Serif 4 (body), IBM Plex Mono (labels/UI), loaded from Google Fonts.
- Respects `prefers-reduced-motion` (disables the candle flicker and other animations for users who request it).
- Fully responsive down to mobile width.
- No external data, no analytics, no tracking, nothing is stored or transmitted anywhere.

## Customizing

Everything content-related lives in two places inside the `<script>` tag at the bottom of the HTML file:

- `steps` array — the 13 principles and their descriptions
- `lessons` array — the 10 checklist items in the game
- The five `.quote-card` blocks in the HTML body — the quotes themselves
- `keywords` array — the keyword chips

Colors and fonts are controlled by CSS custom properties at the top of the `<style>` block (`:root` for light mode, `html.dark` for dark mode), so a full re-theme only requires editing those variables.
