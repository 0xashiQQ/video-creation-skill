# Video Creation Skill

A reusable agent skill for producing polished product, launch, explainer and social demo videos end to end: briefing a video producer agent, capturing real UI and on-chain flows, composing with HyperFrames, rendering, independently auditing the MP4, and delivering with verified proofs.

## What it covers

- **Brief first:** product branding, audience, aspect ratio, length, features to show, must-avoid content.
- **Real flows only:** no staged success; live transactions are verified before recording.
- **Delegated capture and edit:** a self-contained brief for a video producer subagent.
- **HyperFrames composition:** one composition per beat, overlays for branding/HUD/captions, separate audio and SFX tracks.
- **Independent audit:** `ffprobe` stream checks, SHA-256 of the MP4, keyframe review, audio levels, secret scan, and database isolation hashes.
- **Style rules from real review:** steady camera, smooth crossfades, low blink, clean flat stage, top task HUD, exact branding, hidden secrets.

## How to use it

The skill is a single `SKILL.md` file with YAML frontmatter (`name`, `description`, optional `example-prompt`) followed by Markdown instructions.

1. Drop `SKILL.md` into your agent's skills folder (for example `.agents/skills/video-creation/SKILL.md`), or register it with your agent framework's skill loader.
2. Ask your agent for a demo or launch video; the skill's description tells the agent when to apply it.
3. Make sure the tools it expects exist: a video-capable subagent, HyperFrames, and `ffmpeg`/`ffprobe`.

## Requirements

- An agent runtime that supports local skills with YAML frontmatter.
- HyperFrames for composition and rendering.
- `ffmpeg` and `ffprobe` for audit.
- Optional: on-chain or live app access if the video shows real transactions.

## License

MIT
