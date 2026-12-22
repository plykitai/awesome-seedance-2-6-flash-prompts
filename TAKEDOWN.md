# Attribution, Origin Separation & 24-Hour Takedown Policy

Plykit maintains a strict separation between **first-party lab outputs** and **curated public showcases**:

1. **First-Party Plykit Lab Tests (`made_on_plykit: true`)**:
   - Generated internally as controlled commercial benchmarks (e.g. `sd26f-01` through `sd26f-03`).
   - Packaging and prop labels display lowercase `plykit.ai` as a neutral placeholder mark.
2. **Curated Official & Public Community Showcases (`made_on_plykit: false`)**:
   - Included for educational prompt deconstruction, camera-control study, and audio-cue benchmarking (e.g. `sd26f-07` through `sd26f-21`).
   - Each self-hosted clip carries a visible small-text attribution badge in the bottom-right corner (`Official sample · ByteDance · Seedance 2.6 Flash` or `Credit: seedance.tv · Seedance 2.6 Flash`).
   - These clips are **never** labeled or presented as "Made on Plykit".
   - Every entry carries complete 7-field `source_traceability` metadata inside [`data/index.json`](data/index.json).

## 24-Hour Attribution Edit & Removal SLA

All copyrights to third-party public demo videos remain with their respective creators and publishers.

If you are a creator or rights holder and would like an attribution corrected, updated, or removed:
- **Email**: `hello@plykit.ai` (subject: `Takedown / Attribution Request — awesome-seedance-2-6-flash-prompts`)
- **Web Form**: `https://plykit.ai/content-removal`
- **GitHub Issue**: Open an issue in this repository referencing the Prompt ID (e.g. `sd26f-11`)

Verified requests are resolved within **24 hours**.

## License Scope

The MIT license in [`LICENSE`](LICENSE) applies **only** to repository structure, JSON metadata schemas, and original structured prompt deconstructions written by Plykit Contributors.
