# Awesome Seedance 2.6 Flash Commercial Prompts & Workflows

[English](README.md) | [简体中文](README.zh-CN.md)

Commercial prompt patterns, real-brand label-fidelity checks, live per-second credit rules, and honest boundaries for **Seedance 2.6 Flash** — designed for independent DTC brands, boutique merchants, and paid-social agencies running fast 4–30s `720p/1080p` video tests with native synchronized audio.

- **Try Online**: https://plykit.ai/seedance-2-6-flash?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedance-2-6-flash-prompts
- **Flagship 2.6 (4K / ~50 refs)**: https://plykit.ai/seedance-2-6?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedance-2-6-flash-prompts
- **Live Templates**: [Coffee Bar Ad](https://plykit.ai/templates/s26f-coffee-bar-ad?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedance-2-6-flash-prompts) · [Skincare UGC Reel](https://plykit.ai/templates/s26f-skincare-ugc-reel?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedance-2-6-flash-prompts) · [5-Hook Batch Tester](https://plykit.ai/templates/s26f-5hook-batch-tester?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedance-2-6-flash-prompts)
- **Launch Videos (EN/ZH-CN captions)**: [16:9 Launch Trailer](https://youtu.be/eMUH4CPtNho) · [9:16 Shorts](https://youtube.com/shorts/hpwKbl4g8JM)
- **Guides & Comparison**: [Seedance 2.6 vs 2.6 Flash](https://plykit.ai/compare/seedance-2-6-vs-seedance-2-6-flash?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedance-2-6-flash-prompts) · [Workflow Guide](https://plykit.ai/posts/seedance-2-6-flash-workflow-guide?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedance-2-6-flash-prompts)
- **Live Modes**: `text-to-video`, `image-to-video`, `first-last-frame` *(video-input `reference-to-video`, video editing, and clip extension are not yet enabled in the current release)*
- **Verified Pricing & Credits**: **720p = `90 cr/s`** (`4s = 360 cr`, `5s = 450 cr`, `8s = 720 cr`) · **1080p = `180 cr/s`** (`4s = 720 cr`, `5s = 900 cr`, `8s = 1,440 cr`). Flagship Seedance 2.6 720p anchor is `190 cr/s` (**52.6% lower per second** on Flash; 1080p is `180` vs `440 cr/s`, **59.1% lower**). Native audio on/off costs the exact same rate; held credits auto-refund on technical failure or safety block.

> Demo packaging rule: Every prompt in this repo uses lowercase `plykit.ai` as the neutral packaging label so results stay clean, reusable, and free of third-party trademarks. Replace `plykit.ai` with your own brand mark when running your shots.

## Wave 1 — First-Party Plykit Commercial Lab & Templates (6 Entries)

| ID | Commercial Workflow | Mode | Spec & Live Preview | File |
|---|---|---|---|---|
| `sd26f-01` | 8-Second Specialty Coffee Bar Multi-Cut Commercial (Flagship 2.6 Twin) | `T2V` (Live) | `16:9 · 8s · 720p` · [MP4](https://cdn.plykit.ai/media/seedance-2-6-flash/shot-1-flash-t2v.mp4?v=96cb7944) · [Twin 2.6](https://cdn.plykit.ai/media/seedance-2-6-flash/shot-1b-flagship-2-6-twin.mp4?v=bafb9c4c) | [View Prompt](prompts/sd26f-01.md) |
| `sd26f-02` | 8-Second Vertical Skincare UGC-to-Editorial Routine | `I2V` (Live) | `9:16 · 8s · 720p` · [MP4](https://cdn.plykit.ai/media/seedance-2-6-flash/shot-2-flash-i2v.mp4?v=591e6560) | [View Prompt](prompts/sd26f-02.md) |
| `sd26f-03` | 6-Second Mediterranean Rooftop Cobalt Beverage Launch | `R2V` (Preprod showcase; gated off) | `16:9 · 6s · 720p` · [MP4](https://cdn.plykit.ai/media/seedance-2-6-flash/shot-3-flash-r2v.mp4?v=1f76c013) | [View Prompt](prompts/sd26f-03.md) |
| `sd26f-04` | Counter Phone-Snap to Sunlit Boutique Unboxing Reveal (Template) | `FLF` (Live mode) | `9:16 · 4s · 720p · audio` | [View Prompt](prompts/sd26f-04.md) |
| `sd26f-05` | Paid-Social 5-Hook Batch Testing Pattern (Guide) | `T2V / I2V` (Live) | `9:16 · 5s · 720p · 450 cr` | [View Prompt](prompts/sd26f-05.md) |
| `sd26f-06` | Honest Boundary Check: Micro-Text & Jewelry Warning | `Diagnostic` | `Flash vs 2.6 / real macro` | [View Prompt](prompts/sd26f-06.md) |

## Wave 2 — Curated Official & Public Showcase Deconstructions (15 Cases)

> Origin notice: All 15 entries below are **not generated on Plykit** (`made_on_plykit: false`). Each self-hosted clip carries small-text attribution (`Official sample · ByteDance · Seedance 2.6 Flash` or `Credit: seedance.tv · Seedance 2.6 Flash`), full 7-field `source_traceability` in [`data/index.json`](data/index.json), and 24-hour takedown support in [`TAKEDOWN.md`](TAKEDOWN.md).

| ID | Showcase Title | Category | Mode / Spec | Attribution | File |
|---|---|---|---|---|---|
| `sd26f-07` | Miniature Pop-up Book to Full Canal Reveal | Creative Transition | `T2V · 16:9 · 10s` | ByteDance Seed | [View](prompts/sd26f-07.md) |
| `sd26f-08` | Rainy Street Florist Shopfront & Ginger Cat | Local SMB / Floral | `I2V · 16:9 · 6s` | ByteDance Seed | [View](prompts/sd26f-08.md) |
| `sd26f-09` | Misty Forest Bridge Apparel Walk | Outdoor Apparel | `R2V · 16:9 · 10s` | ByteDance Seed | [View](prompts/sd26f-09.md) |
| `sd26f-10` | Vertical 9:16 Miniature Toy & Water Ripple Physics | Toy / Fluid Physics | `T2V · 9:16 · 6s` | ByteDance Seed | [View](prompts/sd26f-10.md) |
| `sd26f-11` | Food Truck Dusk Hand-Off & Natural Dialogue (1080p) | Food / Lip Sync | `T2V · 16:9 · 8s` | ByteDance Seed | [View](prompts/sd26f-11.md) |
| `sd26f-12` | High-Speed Wildlife Takeoff (Vertical) | High-Speed Motion | `T2V · 3:4 · 5s` | ByteDance Seed | [View](prompts/sd26f-12.md) |
| `sd26f-13` | FPV Forest Mountain Bike Action Chase | Action Sports / FPV | `T2V · 16:9 · 5s` | seedance.tv | [View](prompts/sd26f-13.md) |
| `sd26f-14` | Golden-Hour Coastal Lighthouse Drone Sweep | Hospitality / Aerial | `T2V · 16:9 · 5s` | seedance.tv | [View](prompts/sd26f-14.md) |
| `sd26f-15` | Golden-Hour Streetwear Lookbook & Multi-Shot Cut | Apparel / Lookbook | `R2V · 16:9 · 10s` | seedance.tv | [View](prompts/sd26f-15.md) |
| `sd26f-16` | Saturday Cafe Iced Coffee UGC Vlog (Native Speech) | Cafe / Beverage UGC | `T2V · 16:9 · 10s` | seedance.tv | [View](prompts/sd26f-16.md) |
| `sd26f-17` | Venetian Blinds Peek to Mediterranean Courtyard | Home & Lifestyle | `T2V · 16:9 · 5s` | seedance.tv | [View](prompts/sd26f-17.md) |
| `sd26f-18` | Sunrise Beach Doorway to Sunlit Greenhouse Portal | Brand Transition | `FLF · 16:9 · 5s` | seedance.tv | [View](prompts/sd26f-18.md) |
| `sd26f-19` | Night Market Spicy Noodle Food Vlog (Native Foley) | Food ASMR Vlog | `T2V · 16:9 · 8s` | seedance.tv | [View](prompts/sd26f-19.md) |
| `sd26f-20` | Fast Low-Angle Tokyo Street Orbit Portrait | Camera Control | `T2V · 16:9 · 5s` | seedance.tv | [View](prompts/sd26f-20.md) |
| `sd26f-21` | 14s Multi-Shot Train Dialogue Drama (Lip Sync) | Multi-Shot Dialogue | `T2V · 16:9 · 14s` | seedance.tv | [View](prompts/sd26f-21.md) |

## When NOT to Use Seedance 2.6 Flash

| Requirement | Why Flash Is Not the Right Pick | Better Alternative |
|---|---|---|
| **Final 4K master delivery** | Flash caps at `1080p` (`720p` and `1080p` only) | Switch winning shots to Flagship Seedance 2.6 |
| **Ultra-cheap `480p` rough drafts** | Flash does not offer a `480p` tier | Use Seedance 2.5 when `480p` blocking is enough |
| **Video-input R2V, editing, or extension** | Video-input R2V is not yet enabled in the current release; editing and extension stay closed | Use `image-to-video` / `first-last-frame` on Flash or Flagship 2.6 |
| **More than ~20 reference assets** | Reference capacity is narrowed (~20 vs ~50 on flagship) | Use Flagship Seedance 2.6 |
| **Tiny curved micro-print or macro jewelry** | Fine curved typography can soften during fast motion | Slow the move, enlarge print, or shoot real macro |

## Agent Skill

See [`skills/seedance-2-6-flash/SKILL.md`](skills/seedance-2-6-flash/SKILL.md) for machine-readable prompt rules, live pricing, validation constraints, and honest boundaries.

## Source Traceability & 24h Takedown Policy

Every entry in [`data/index.json`](data/index.json) carries explicit public-export eligibility (`eligible: true`, `visibility: "public"`) and 7-field attribution metadata (`author`, `source_type`, `source_url`, `license`, `verified_mode`, `recorded_at`, `takedown_contact`).

- **License**: MIT for repo structure, JSON metadata, and original commercial workflow notes.
- **Origin Separation & 24h Takedown**: Full policy in [`TAKEDOWN.md`](TAKEDOWN.md). Contact `hello@plykit.ai` or open a GitHub Issue; verified requests are resolved within **24 hours**.

## Independent Access Notice

Plykit provides independent web access to AI video models and is not affiliated with or endorsed by ByteDance.
