# Attributions

This repository vendors **5 of 13** skill **bundles** from
[Jahrome907/minecraft-agent-skills](https://github.com/Jahrome907/minecraft-agent-skills)
— each bundle is a complete subdir tree (`SKILL.md` + `references/*.md` +
`scripts/*.sh|mjs`) — so a single `npx skills add` lands a curated,
no-overlap Minecraft development kit with **18 vendored files** total.

## Upstream: Jahrome907/minecraft-agent-skills

- **Source repository**: <https://github.com/Jahrome907/minecraft-agent-skills>
- **License**: MIT (Copyright 2026 Jahrome907)
- **Vendored subset**: 5 of 13 skill bundles (18 vendored files total — see Vendored bundles below)
- **Why this subset, not the full 13**: To avoid content overlap. The full
  upstream bundle has 5 strong-subset pairs and 3 partial-overlap pairs that
  make installing the full bundle redundant for most buyers. We picked the 5
  skills with zero content overlap that together cover NeutralBeats' Minecraft
  buyer demographic (per a 92-buyer survey from June 2026: 11 respondents
  explicitly mentioned Minecraft domains, plus implicit demand from adjacent
  datapack/server-admin workflows).

### License reproduction (MIT)

```
MIT License

Copyright (c) 2026 Jahrome907

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Vendored skill bundles (5 of 13)

Each row = 1 vendored subdir. The "Files" column counts every item landing in
the agent's `~/.claude/skills/<skill>/` (or equivalent) after `npx skills add`.
All files are byte-identical with upstream HEAD at vendor time.

| Bundle dir                | Upstream path                                       | Files |
|---------------------------|-----------------------------------------------------|------:|
| `minecraft-plugin-dev/`   | `plugins/minecraft-codex-skills/skills/minecraft-plugin-dev/`   | 3 |
| `minecraft-modding/`      | `plugins/minecraft-codex-skills/skills/minecraft-modding/`      | 6 |
| `minecraft-multiloader/`  | `plugins/minecraft-codex-skills/skills/minecraft-multiloader/`  | 3 |
| `minecraft-datapack/`     | `plugins/minecraft-codex-skills/skills/minecraft-datapack/`     | 3 |
| `minecraft-testing/`      | `plugins/minecraft-codex-skills/skills/minecraft-testing/`      | 3 |

Per-bundle file inventory:

| Bundle                    | SKILL.md | `references/`                                    | `scripts/`                                     |
|---------------------------|:--------:|--------------------------------------------------|------------------------------------------------|
| `minecraft-plugin-dev/`   | ✓        | `runtime-patterns.md`                            | `validate-plugin-layout.sh`                    |
| `minecraft-modding/`      | ✓ (Forge 1.20.1 lane restored) | `common-patterns.md`, `fabric-api.md`, **`forge-1.20.1-api.md`**, `neoforge-api.md` | `check-build.sh` |
| `minecraft-multiloader/`  | ✓        | `architectury-reference.md`                      | `check-version-sanity.sh`                      |
| `minecraft-datapack/`     | ✓        | —                                                | `jq-shim.mjs`, `validate-datapack.sh`          |
| `minecraft-testing/`      | ✓        | `test-layouts.md`                                | `validate-test-layout.sh`                      |

### NOT vendored (8 of 13, with reason)

- `minecraft-essentials-ops` — SUBSET of `minecraft-plugin-dev`. EssentialX-only patterns are already covered by plugin-dev lifecycle/APIs.
- `minecraft-worldedit-ops` — SUBSET of `minecraft-plugin-dev`. WorldEdit API integration patterns are also covered by plugin-dev.
- `minecraft-server-admin` — OVERLAPS with `minecraft-plugin-dev` (Paper API lifecycle + ops).
- `minecraft-ci-release` — Niche: GitHub Actions for tagged mod builds; not a development skill per se.
- `minecraft-imagegen` — Niche: requires host with image-gen capability; orthogonal to dev work.
- `minecraft-resource-pack` — Orthogonal to dev: asset authoring (textures, models), not code.
- `minecraft-commands-scripting` — PARTIAL OVERLAP with `minecraft-datapack` (`.mcfunction` deep-dive is a subset of full datapack authoring). Optional add-on if heavy datapack work.
- `minecraft-world-generation` — PARTIAL OVERLAP with `minecraft-modding` (custom biomes/dimensions build on top of modding's data-gen).

Buyers who specifically need any of these 8 skills can install the full
Jahrome907 bundle separately: `npx skills add Jahrome907/minecraft-agent-skills -a <agent>`.

## Re-syncing with upstream

The bundle files are byte-identical snapshots at vendor time. To refresh
from upstream:

1. `GET https://api.github.com/repos/Jahrome907/minecraft-agent-skills/git/trees/main?recursive=1`
2. For each `<skill>/` we vendored, replace the entire subdir tree
   (`SKILL.md` + every `references/*.md` + every `scripts/*.sh|mjs`) by
   `curl https://raw.githubusercontent.com/Jahrome907/minecraft-agent-skills/main/plugins/minecraft-codex-skills/skills/<skill>/<file>`
3. Verify byte-equality per file (`sha256sum` ours vs. downloaded)
4. Update the `Vendored at:` timestamp below
5. Re-evaluate dropped skills for any that the upstream author newly enriched
6. Update `README.md` bundle layout + `ATTRIBUTIONS.md` per-bundle tables accordingly

**Vendored at**: 2026-06-30
**Top-of-tree re-sync**: 2026-06-30 (restored full per-skill bundles; Forge 1.20.1 re-included in `minecraft-modding/` after upstream PR #9)
**Repository status**: ⚠️ DEPRECATED — superseded by upstream Jahrome907/minecraft-agent-skills; the FunPay wizard now installs directly from upstream (13 skill bundles, Forge 1.20.1 lane active). This wrapper is preserved for historical reference only and will NOT be re-synced.
**Upstream HEAD at vendor time**: refer to git log of `Jahrome907/minecraft-agent-skills` main branch

## Author

Packaging layer maintained by **Neutralthiscrazy** (NeutralBeats — FunPay API
key marketplace, <https://docs-key.neutralbeats.com>).

This repository is a **packaging/repository layer only**. Skill content
quality, correctness, and updates are the sole responsibility of the upstream
author Jahrome907.
