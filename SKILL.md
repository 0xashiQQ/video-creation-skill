---
name: video-creation
description: Produce a polished product, launch, explainer or social demo video
  end to end by delegating to a video producer subagent - brief, real UI and
  on-chain capture, HyperFrames composition, render, independent audit, and
  delivery. Use when asked to make a video of a working app, wallet or website.
example-prompt: Make a launch video of our wallet showing a real transfer, with
  clean branding and a top task HUD.
---

# Video creation

## Intended outcome

A post-ready MP4 (plus an editable HyperFrames project) that shows a real, working product flow, is visually clean, has verified proofs for anything it claims, and passes an independent audit before delivery.

## Roles

- **You (orchestrator):** own the brief, the proofs, the audit and the final message. You approve what gets shown.
- **Video producer subagent:** does the capture, composition, render and its own checks. Delegate with a standalone brief; it cannot see your chat.
- **Observer subagent:** independently audits the clips and timeline against the simple step-by-step guide so the producer stays on track without mixing sections or adding extra clutter.

## Workflow

1. **Collect the brief.** Product name and exact branding, audience, aspect ratio (16:9 for launch pages, 9:16 for shorts), length target, features to show, and any must-avoid content.
2. **Verify the flows are real.** For anything on-chain or live, confirm the transactions settle (e.g. `HardFinal`) before recording. Never stage a fake success, and show real interactive setups and full step-by-step flows rather than mocks or skipped steps. If a demo wallet is needed, ask the owner to fund a throwaway address and keep its keys outside shared folders.
3. **Delegate capture and edit.** Send one self-contained brief: what to record in a strict **Action -> Result/Wallet Proof -> Next Section** order (without mixing sections or adding clutter), branding text, HUD style, camera & framing style (use `object-fit: contain; object-position: center` at plate-matched dimensions like `1280x920` or `1920x1080` so zero modals, headers, or buttons are cropped; use slow cursor moves for walkthroughs or beat-locked `129 BPM` cuts for kinetic launch films), audio style (calm low-volume music for walkthroughs, or beat-synced track + crisp SFX at `-16 LUFS` for kinetic launch films), isolation rules (do not touch primary databases, repos or git state), and what "done" means (`ffprobe`, SHA-256, `hyperframes check`, hashes unchanged).
4. **Compose with HyperFrames.** Each beat is a composition under `compositions/`, wired in `index.html` with start/duration tracks; trim out any pre-sync `"Loading..."` spinners or stale/failed rows before settled `HardFinal` states, keep bottom overlay bands above UI rows (`height: calc(100% - bandHeight)`), and for stress-test launches include a `~5.6s` rapid-fire cascade pairing `50–100` verified `HardFinal` `/scan` proof cards with `0` black frames.
5. **Audit independently (frame-by-frame & word-by-word).** Assign an independent QA/observer subagent to audit the rendered MP4, every extracted keyframe, and every `compositions/*.html` file word-by-word for cropped UI, border-clipping stamps, stale numbers/badges, `"Loading..."` leftovers, and 1:1 text-to-footage sync. Fix any defect and re-audit before delivery. Check the MP4 yourself: `ffprobe`, `Get-FileHash`, audio levels via `ffmpeg` (`ebur128`), secret scan, and primary `gateway.db*` hashes against baseline.
6. **Deliver.** Post the MP4 link, the editable project, a compact table of the flows and verified proofs, and honest notes for anything skipped or not checked by ear.

## Style rules that survived owner review

- **Strict step-by-step order.** Structure walkthroughs as **Action -> Result/Wallet Proof -> Next Section** without mixing sections, toggling themes, or adding extra clutter so viewers can follow each feature cleanly.
- **1:1 full-screen at 1.00x.** Record product and wallet demos as normal 1:1 full-screen captures at 1.00x with zero zoom effects, using slow cursor moves and 2-3 second pauses at every step so viewers can follow easily.
- **Real flows end-to-end.** Show real interactive setups (such as CLI or wallet onboarding) and full step-by-step flows rather than mocks or skipped steps.
- **Calm, low-volume audio.** Use a calm, low-volume background music track; omit click and typing sound effects unless they match perfectly.
- **Smooth over snappy.** Scene changes fade through the background (about 0.5-0.8s ease-in-out); state changes crossfade instead of hard swaps.
- **Low blink.** Keep flashes, pulses and rapid indicator blinks to a minimum; each beat should read calmly.
- **Pure clean stage.** A flat background (pure white or a single dark tone) with only a soft shadow under the app window beats a busy grid or glow.
- **Exact branding.** Use the product's real name and tagline, verified against the app's source, not memory.
- **No trailing periods on display text.** Never put trailing periods (`.`) on short display words, stacked headlines, or short sentences (e.g. `SETTLED` / `LIVE`, never `SETTLED.` / `LIVE.`). Numeric index markers (`01.`, `02.`, `1.`, `2.`) may keep periods.
- **Hide secrets.** Blur recovery phrases, keys and unlock screens; scan frames before delivery.

## Verification checklist

- [ ] MP4 hash matches the reported SHA-256
- [ ] `ffprobe`: expected resolution, fps, codecs, duration
- [ ] Observer subagent confirmed clips follow the simple step-by-step guide without mixed sections or extra clutter
- [ ] Every claimed transaction verified on the explorer/RPC
- [ ] `hyperframes check --json`: 0 errors (read warnings, report them honestly)
- [ ] Audio levels measured (calm, low-volume background music, no mismatched click/typing SFX); say if not auditioned
- [ ] No secrets in frames or project files
- [ ] Primary `gateway.db*` hashes unchanged; repo git status untouched
- [ ] Temp servers, ports, browser profiles and temp DBs cleaned up
