---
name: video-creation
description: Produce a polished product, launch, explainer or social demo video end to end by delegating to a video producer subagent - brief, real UI and on-chain capture, HyperFrames composition, render, independent audit, and delivery. Use when asked to make a video of a working app, wallet or website.
example-prompt: Make a launch video of our wallet showing a real transfer, with clean branding and a top task HUD.
---

# Video creation

## Intended outcome

A post-ready MP4 (plus an editable HyperFrames project) that shows a real, working product flow, is visually clean, has verified proofs for anything it claims, and passes an independent audit before delivery.

## Roles

- **You (orchestrator):** own the brief, the proofs, the audit and the final message. You approve what gets shown.
- **Video producer subagent:** does the capture, composition, render and its own checks. Delegate with a standalone brief; it cannot see your chat.

## Workflow

1. **Collect the brief.** Product name and exact branding, audience, aspect ratio (16:9 for launch pages, 9:16 for shorts), length target, features to show, and any must-avoid content.
2. **Verify the flows are real.** For anything on-chain or live, confirm the transactions settle (e.g. `HardFinal`) before recording. Never stage a fake success. If a demo wallet is needed, ask the owner to fund a throwaway address and keep its keys outside shared folders.
3. **Delegate capture and edit.** Send one self-contained brief: what to record, branding text, HUD style, camera style, transition style, audio style, isolation rules (do not touch primary databases, repos or git state), and what "done" means (ffprobe, SHA-256, check report, hashes unchanged).
4. **Compose with HyperFrames.** Each beat is a composition under `compositions/`, wired in `index.html` with start/duration tracks; branding, HUD and captions as overlays; audio bed plus short SFX on separate tracks.
5. **Audit independently.** Do not trust only the producer's report. Check the MP4 yourself: `ffprobe` (resolution, fps, codecs, duration), `Get-FileHash` against the reported SHA-256, a frame/keyframe review, audio levels via `ffmpeg` metrics, a secret scan of the shared folder, and the primary database hashes against baseline.
6. **Deliver.** Post the MP4 link, the editable project, a compact table of the flows and verified proofs, and honest notes for anything skipped or not checked by ear.

## Style rules that survived owner review

- **Steady camera wins.** No zoom punches or push-ins between beats; one locked framing, or at most a very slow drift.
- **Smooth over snappy.** Scene changes fade through the background (about 0.5-0.8s ease-in-out); state changes crossfade instead of hard swaps.
- **Low blink.** Keep flashes, pulses and rapid indicator blinks to a minimum; each beat should read calmly.
- **Pure clean stage.** A flat background (pure white or a single dark tone) with only a soft shadow under the app window beats a busy grid or glow.
- **HUD at the top.** A centered task bar with step badges and a progress track makes the flow easy to follow.
- **Exact branding.** Use the product's real name and tagline, verified against the app's source, not memory.
- **Hide secrets.** Blur recovery phrases, keys and unlock screens; scan frames before delivery.

## Verification checklist

- [ ] MP4 hash matches the reported SHA-256
- [ ] `ffprobe`: expected resolution, fps, codecs, duration
- [ ] Every claimed transaction verified on the explorer/RPC
- [ ] `hyperframes check --json`: 0 errors (read warnings, report them honestly)
- [ ] Audio levels measured; say if not auditioned
- [ ] No secrets in frames or project files
- [ ] Primary `gateway.db*` hashes unchanged; repo git status untouched
- [ ] Temp servers, ports, browser profiles and temp DBs cleaned up
