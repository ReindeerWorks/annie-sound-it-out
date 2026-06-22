# Sound It Out! 🔤

A tablet-first phonics game for Hayden (4+). She decodes simple 3-letter (CVC)
words by tapping each letter to hear its **sound** (not its name), blending the
sounds together, then matching the word to a picture.

- **Single self-contained `index.html`** — vanilla HTML/CSS/JS, no frameworks, no build step.
- Pictures are emoji; the only external dependency is the shared
  [`celebrate.js`](https://reindeerworks.github.io/hayden-shared-assets/celebrate.js).
- Letter sounds use the Web Speech API. The per-letter sound map lives in one
  clearly-labelled `LETTER_SOUNDS` object at the top of the `<script>` so it's
  trivial to tune by ear or later swap for recorded clips.

Live: https://reindeerworks.github.io/hayden-sound-it-out/
