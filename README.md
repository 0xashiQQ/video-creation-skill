# Video Creation Skill

A reusable agent skill for producing polished product, launch, explainer, and social demo videos end to end: briefing a specialized multi-agent team, capturing real live-executed UI and on-chain flows, composing with HyperFrames, running an independent frame-by-frame & word-by-word QA audit, and delivering with verified proofs.

## Multi-Agent Team & Skill Pairing

Tested across a **4-agent production pipeline**:

| Agent Role | Paired Skills | What It Owns |
| :--- | :--- | :--- |
| **Orchestrator / Brain** (`0xbuilder[ashiQ]`) | `video-creation` + `prompt-architect-briefing` | Brief, scope, proof verification, DB hash checks, final delivery |
| **On-Chain QA Tester** (`Retium Live On-Chain QA Tester`) | `retium-onchain-demo-testing` | Isolated testnet wallet funding (`RETIUM_TEST_ISOLATION=1`), `HardFinal` RPC verification |
| **Video Director & Editor** (`Retium Video & Social Producer`) | `kinetic-launch-video-studio` + `retium-video-capture` + `hyperframes-video-editing` | Live UI captures (`1280x920` / `1920x1080` `object-fit: contain`), `129 BPM` HyperFrames + GSAP compositions, `-16 LUFS` audio mix, MP4 render |
| **Frame & Story QA Director** (`Retium Video Frame & Story QA Director`) | `kinetic-footage-fit-and-proof-qa` + `verification-before-completion` | Independent frame-by-frame & word-by-word audit (zero cropped UI, zero `"Loading..."` spinners, exact badge/number sync) |

## Multi-Color & Multi-Template Support

Pair this orchestrator skill with [`kinetic-launch-video-studio-skill`](https://github.com/0xashiQQ/kinetic-launch-video-studio-skill) for consistent quality across:
- **Color Vibes:** Flame Orange Poster (`#FF4A1C`), Electric Cobalt (`#1D5BFF`), Pure Emerald (`#00D65B` / `#9DFF4A`), Mixed Duotone, or Product-Adaptive.
- **Templates:** Calm `1.00x` walkthroughs, Poster Split live execution scenes, Full-Bleed UI + Bottom Telemetry Band (`height: calc(100% - bandHeight)`), and `5.6s` `50–100` TX Rapid-Fire Proof Cascades (`0` black frames).

## How to use it

The skill is a single `SKILL.md` file with YAML frontmatter (`name`, `description`, optional `example-prompt`) followed by Markdown instructions.

1. Drop `SKILL.md` into your agent's skills folder (for example `.agents/skills/video-creation/SKILL.md`), or register it with your agent framework's skill loader.
2. Ask your agent for a demo or launch video; the skill's description tells the agent when to apply it.
3. Make sure the tools it expects exist: a video-capable subagent, an independent QA subagent, HyperFrames, and `ffmpeg`/`ffprobe`.

## Requirements

- An agent runtime that supports local skills with YAML frontmatter.
- HyperFrames for composition and rendering.
- `ffmpeg` and `ffprobe` for audit.
- Optional: on-chain or live app access if the video shows real transactions.

## License

MIT
