# LongSocialBench slides

Slidev deck for **Using LLMs to Understand Long Conversations**, a 15-minute
talk on LongSocialBench (Liu et al., EMNLP 2026) for DS 5690, Generative AI.

## Run it

```bash
npm install
npm run dev      # http://localhost:3030
npm run build    # static site in dist/
```

For a PDF, add the exporter first:
`npm i -D playwright-chromium && npx slidev export`.

A snapshot of the deck is committed as `longsocialbench-slides.pdf` (13 pages).
The answers on the final slide are click-to-reveal, so the PDF shows the
questions only; they are also written out in that slide's speaker notes.

## Layout

```
slides.md              the deck; speaker notes are HTML comments
style.css              global design system (deck theme overrides)
components/            DeckFooter, DemoActivity, QuestionReveal
public/                icons, illustrations, demo QR code
```

Rules of the deck: every slide uses `class: deck`; styles live in `style.css`,
never in a slide's `<style>` block. Only the components the deck mounts are
kept.

## Notes on the figures

- Benchmark numbers come from the paper: 94 discussions, 1,462 questions,
  73K median tokens, 18 models, and the Claude Opus 4.7 510-item component
  diagnostic (63.1 / 66.7 / 81.4 / 98.6).
- The Thread Detective demo is the partner's game at
  <https://ksagithub1.github.io/longsocialbench-paper-presentation/demo/>; the QR
  code in `public/` points there.
- Platform icons are Simple Icons (CC0). Feather icons are MIT; the licence is
  included at `public/icons/feather/LICENSE.txt`.
