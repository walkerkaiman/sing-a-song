# Sing-A-Thing

A physical-modeling voice synthesizer, forked from [CHIMERA](https://github.com/jamesondh/chimera-vocal-synth)
and tuned for one job: a **singing cabinet** at the venue. A visitor presses a button, says
something into a mic, an on-device model turns it into lyrics, and this engine sings them —
on screen and out loud — with background music under everything and an arcade joystick that
bends and vibrates the voice live.

Every sound still comes from a simulated airway (lungs, vocal folds, a branched vocal tract,
lips, nose) — no samples, no neural audio. The engine is Rust, compiled to WebAssembly for an
AudioWorklet; the cabinet embeds it **natively** (cpal callback, no browser audio) with this
repo's page as the display surface.

## How the pieces fit

- **This repo** — the engine + web UI (the venue fork of CHIMERA). All synthesis, articulation,
  the vector display, the 3D head.
- **The cabinet app** — a private Rust repo (`sing-a-thing`) that embeds this as a git submodule,
  runs the engine in-process, and adds the session state machine, mic/ASR, MIDI, background
  music, joystick input, and the injected kiosk overlays.
- Upstream's own README is kept at [CHIMERA.md](CHIMERA.md) — engine architecture, vision, and
  contribution rules still live there.

## Venue changes to upstream

- The head shows in **3D on load** (`view.threeD` starts true; the 2D sagittal view remains one
  toggle away and is where the draggable handles live).
- The caliper area tag flips **behind** the constriction when the lips are the tightest point,
  so it never collides with the sung lyric words (2D and 3D both).
- Layout lint (`bun run lint:layout`, 270 views × 9 window sizes) and the headless browser e2e
  (`bun tools/e2e.ts`) are the CI acceptance gates — treat both as RED/GREEN tests.

## Develop

```bash
bun install
bun run test          # wasm build, cargo tests, bun tests
bun run typecheck     # tsc --noEmit
bun run lint:layout   # needs: bunx playwright-core install chromium-headless-shell
```

The lint tool starts its own throwaway vite server; the e2e needs a preview
(`node node_modules/vite/bin/vite.js preview --port 4173`) and is judged only by the
error list under `console errors:` in its output.
