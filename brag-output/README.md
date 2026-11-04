# Draculin launch video

Source of the 22.5 s launch video shown in the main README. The published render is [`../docs/draculin-brag.mp4`](../docs/draculin-brag.mp4).

- `brag-plan.md`: concept and storyboard.
- `composition-brief.md`: handoff brief for the composition.
- `composition/`: the [Hyperframes](https://github.com/heygen-com/hyperframes) project (HTML + GSAP).

## Re-render

Requires Node.js. From `composition/`:

```bash
npm run check    # lint, layout, contrast and audio checks
npm run dev      # live preview in the browser
npx --yes hyperframes@0.9.12 render --quality delivery --output ../brag.mp4
```

The render is written to `brag-output/brag.mp4`, which is gitignored.

## Credits

The phone UI is a recreation of the Draculin app drawn in HTML, not a screen capture. The typed question, the "7 ml" reading and the pad image are made up.

- Music: Sascha Ende, [ende.app](https://ende.app) (CC BY 4.0).
- Sound effects: CC0 (Kenney.nl and unicae_games).
