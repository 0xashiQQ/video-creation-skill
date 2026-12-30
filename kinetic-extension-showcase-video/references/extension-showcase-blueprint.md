# Extension & Feature Showcase Blueprint (129 BPM · Non-Green Editorial)

Reference architecture derived from the verified `haw-wallet-011-showcase` production (`46.5000s`, `1,395` frames @ `30 fps`, `0` black frames, `-19.7 LUFS`).

## 1. Color Tokens & Surface Alternation

```css
:root {
  --paper: #F1ECE0;   /* Warm Bone */
  --ink: #0C0C0B;     /* Deep Ink */
  --accent: #FF4A1C;  /* Flame Orange */
  --accent-2: #7C3AED;/* Electric Violet */
  --emerald: #10B981; /* Settled proof badge accent only */
}
```

Alternate surface polarity on every cut so consecutive shots never share the same background:
- **Hook (`s01`):** `Accent (#FF4A1C)` -> `Paper (#F1ECE0)` -> `Accent-2 (#7C3AED)` -> `Ink (#0C0C0B)`
- **Split Acts (`s02..s06`):** `Paper` (shadow `--accent`) <-> `Ink` (shadow `--accent-2`) <-> `Accent` (shadow `--ink`) <-> `Accent-2` (shadow `--ink`)
- **Bridge + Recap (`s07`) & Endcard (`s08`):** Rapid polarity flips across all 4 tokens -> held `Paper` endcard with receipt cards.

## 2. Plate Geometry (1920x1080 Stage)

| Surface Type | Capture Resolution | HyperFrames `.view` Plate | CSS Fit |
| :--- | :--- | :--- | :--- |
| Extension Popup | `800x1200` | `472x840` (`plate-vr` / `plate-vl`) | `object-fit: contain` |
| Extension Side Panel | `920x1640` | `472x840` (`plate-vr` / `plate-vl`) | `object-fit: contain` |
| dApp + Centered Approval | `1920x1520` | `984x779` (`plate-wr` / `plate-wl`) | `object-fit: contain` |

- Portrait split (`plate-vr` at `left: 1344px; top: 118px`, `plate-vl` at `left: 96px; top: 118px`): headline `.ln` `108px`, sub `.serif` `54px`, stat `.mono` `28px`.
- Wide split (`plate-wr` at `left: 872px; top: 148px`, `plate-wl` at `left: 64px; top: 148px`): headline `.ln` `76px`, sub `.serif` `40px`, stat `.mono` `28px`.
- Border & shadow: `border: 4px solid var(--ink)` (or `var(--paper)` on dark) + `box-shadow: 22px 22px 0 var(--accent)` (or `var(--accent-2)`).

## 3. 8-Scene Beat-Locked Timeline (`129 BPM`, `0.465116 s/beat`)

Snap all scene boundaries to `Math.round(t * 30) / 30` and switch sibling `.shot` visibility with `tl.set` `0.02s` before cuts:

1. **`s01-hook` (`0.0000 -> 3.7333s`, 8 beats):** 4-5 hot-on-frame-0 kinetic typographic cards naming the product, live network, zero mocks, and flow count.
2. **`s02-launch-accounts` (`3.7333 -> 12.6000s`):**
   - Shot A: Popup -> Side Panel launch + Vault Unlock.
   - Shot B: Assets overview + Account Switcher (`Account 1 <-> Account 2`).
3. **`s03-receive-send` (`12.6000 -> 20.5333s`):**
   - Shot A: Receive QR + Copy Address (`Copied Address`).
   - Shot B: Native Send -> Review -> Confirm -> `HardFinal` receipt.
4. **`s04-safehouse` (`20.5333 -> 24.7333s`):** Token conversion / core protocol action -> `HardFinal` receipt.
5. **`s05-dapp-approval` (`24.7333 -> 33.6000s`):**
   - Shot A: dApp Connect -> centered Approval window -> Connect.
   - Shot B: dApp Transfer -> centered Approval window -> Approve & Send -> `HardFinal` receipt.
6. **`s06-activity-lock` (`33.6000 -> 38.2667s`):** Activity feed showing our-wallet-only `HardFinal` receipts -> Header Lock -> Locked vault screen.
7. **`s07-bridge-recap` (`38.2667 -> 42.9333s`):** 2-beat Riser bridge + 8-beat Rapid Feature & Proof Recap (`01..07` + `3/3 HARD_FINAL`).
8. **`s08-endcard` (`42.9333 -> 46.5000s`):** Held Warm Bone endcard with verified transaction IDs and `01..07` feature index.

## 4. Audio Lane Map (Zero Overlap per Lane)

- **Track `3`:** BGM (`launch-energetic.mp3`, `data-volume="0.88"`, `data-fade-out="0.8"`)
- **Track `10`:** Riser (`riser.mp3`, cresting into Recap drop, `data-volume="0.28"`)
- **Track `4`:** Scene anchors & transitions (`impact-bass-1`, `whoosh`, `whoosh-short`, `shutter-hit`)
- **Track `5`:** UI clicks & `HardFinal` confirmation `ping.mp3` cues
- **Track `6`:** Secondary micro-ticks (`click-soft.mp3`) during rapid recap
