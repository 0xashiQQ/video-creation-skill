---
name: kinetic-extension-showcase-video
description: Create a beat-locked, 1080p editorial split-screen testing and feature-showcase video for any browser extension or multi-surface web app using live isolated captures, non-green designer palettes, HyperFrames + GSAP, and dual Critic + Frame-Fit QA. Use when asked to showcase every extension/app feature with live on-chain or backend proofs.
example-prompt: Make a full testing and feature-showcase video of our browser extension showing every flow live on-chain (popup, side panel, account switch, receive, send, swap, dApp approval, activity, lock) in a non-green editorial style.
---

# Kinetic Extension & Feature Showcase Video

Produce a `1920x1080`, `30 fps` CFR, `129 BPM` beat-locked testing and feature-showcase MP4 in HyperFrames and GSAP that proves **every real feature end-to-end** with zero cropped UI, zero fake mocks, and a crisp non-green editorial aesthetic.

Before authoring, read [references/extension-showcase-blueprint.md](references/extension-showcase-blueprint.md) for the exact plate dimensions, palette tokens, CSS classes, beat-grid math, and audio lane layout.

## 1. End-to-End 4-Agent Workflow

1. **Brief & Proof Plan (Orchestrator):** Inventory every feature/flow to test, confirm strict workspace/DB isolation (`RETIUM_TEST_ISOLATION=1` or equivalent temp state), lock a non-green palette, and verify baseline `gateway.db*` / repo hashes.
2. **Live Isolated Capture (Producer / QA):** Record every flow live against real backend/testnet state (never mock responses). Capture portrait extension surfaces (`Popup` + `Side Panel`) and wide `dApp + centered Approval` surfaces at exact aspect-matched viewports so `object-fit: contain` shows 100% of every modal, QR code, address, and `HardFinal` receipt.
3. **HyperFrames + GSAP Composition & Render (Producer):** Wire 8 beat-locked scenes (`s01-hook` .. `s08-endcard`) in `index.html`, alternate surface polarity across cuts, add crisp cursor + click-ring choreography inside `.view`, mix BGM + riser + non-overlapping SFX, and render `--quality delivery --video-frame-format png`.
4. **Dual Independent QA Gate (Critic + Frame-Fit Director):**
   - **Taste & Slop Critic:** Inspect full MP4 for non-green palette discipline, zero AI-slop tells (no neon glow, glassmorphism, boxed slides, or dead holds), clean typography, and tight 129 BPM pacing.
   - **Frame & Story QA Director:** Inspect extracted full-res frames from every scene/shot to confirm `0%` cropped UI/modals, our-wallet-only verified receipts, `1:1` text-to-footage sync, `0` black frames, and `ffprobe` / `ebur128` compliance.

## 2. Non-Green Designer Palette & Typography

Default showcase palette (**Flame Orange × Electric Violet Editorial**):
- **Warm Bone (`#F1ECE0`)**, **Deep Ink (`#0C0C0B`)**, **Flame Orange (`#FF4A1C`)**, **Electric Violet (`#7C3AED`)**.
- Authentic UI status pills (e.g., settled `HardFinal` green badges inside the recorded app) remain untouched inside `.view`, while all graphic plates, shadows, badges, and headlines stay strictly non-green.
- Bundle local `.woff2` fonts in `assets/fonts/`: `Archivo` (`wght 900`, `wdth 125`), `Instrument Serif` Italic, and `DM Mono` `500`, layered with a subtle `grain.png` overlay and corner registration crosshairs (`.reg`).
- **Display Punctuation Rule:** Never place trailing periods (`.`) on short display words, stacked headlines, or short sentences (e.g. `SETTLED` / `LIVE`, never `SETTLED.` / `LIVE.`). Numeric index markers (`01.`, `02.`, `03.`, `1.`, `2.`, `3.`) may keep periods.

## 3. Exact Viewport-to-Plate Fit (Zero Cropped UI)

Match capture resolution directly to the HyperFrames `.view` plate ratio and render with `object-fit: contain`:
- **Portrait Extension Flows (`Popup` / `Side Panel`):** Capture `800x1200` (Popup) and `920x1640` (Side Panel) and mount in `472x840` plates (`plate-vr` right / `plate-vl` left).
- **Wide `dApp + Approval` Flows:** Capture `1920x1520` (`1.2632` ratio) and mount in `984x779` plates (`plate-wr` right / `plate-wl` left) so both the dApp page and centered Approval window remain 100% uncropped.
- Trim pre-sync spinners and mask all password/key inputs.

## 4. Verification Gate Before Delivery

- [ ] `npx hyperframes lint --json` and `npx hyperframes check --json` exit `0` errors
- [ ] `ffprobe`: `1920x1080`, `30 fps` CFR, `yuv420p`, H.264 + AAC `48 kHz` stereo
- [ ] `ffmpeg blackdetect`: `0` black frames; `ebur128`: `-20` to `-14 LUFS`, `<= -1.0 dBFS` true peak
- [ ] Critic + Frame-Fit QA Directors both return `PASS` on rendered MP4
- [ ] Baseline DB/repo SHA-256 hashes unchanged; temp relay/profiles cleaned up
