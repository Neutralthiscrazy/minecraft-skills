# Attributions

This repository vendors **5 of 13** `SKILL.md` files from
[Jahrome907/minecraft-agent-skills](https://github.com/Jahrome907/minecraft-agent-skills)
to provide a curated, no-overlap Minecraft development skill bundle
installable via a single `npx skills add` command.

## Upstream: Jahrome907/minecraft-agent-skills

- **Source repository**: <https://github.com/Jahrome907/minecraft-agent-skills>
- **License**: MIT (Copyright 2026 Jahrome907)
- **Vendored subset**: 5 of 13 SKILL.md files (see Vendored skills below)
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

### Vendored skill files (5 of 13)

| Vendored directory            | Upstream path                                       |
|-------------------------------|-----------------------------------------------------|
| `minecraft-plugin-dev/`       | `.agents/skills/minecraft-plugin-dev/SKILL.md`     |
| `minecraft-modding/`          | `.agents/skills/minecraft-modding/SKILL.md`        |
| `minecraft-multiloader/`      | `.agents/skills/minecraft-multiloader/SKILL.md`    |
| `minecraft-datapack/`         | `.agents/skills/minecraft-datapack/SKILL.md`       |
| `minecraft-testing/`          | `.agents/skills/minecraft-testing/SKILL.md`        |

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

The `SKILL.md` files are snapshots at vendor time. To refresh from upstream:

1. `GET https://api.github.com/repos/Jahrome907/minecraft-agent-skills/git/trees/main?recursive=1`
2. For each `.agents/skills/<name>/SKILL.md` we vendored, replace the
   corresponding file in this repo's `<name>/` directory
3. Update the `Vendored at:` timestamp below
4. Re-evaluate dropped skills for any that the upstream author newly enriched

**Vendored at**: 2026-06-29
**Upstream HEAD at vendor time**: refer to git log of `Jahrome907/minecraft-agent-skills` main branch

## Author

Packaging layer maintained by **Neutralthiscrazy** (NeutralBeats — FunPay API
key marketplace, <https://docs-key.neutralbeats.com>).

This repository is a **packaging/repository layer only**. Skill content
quality, correctness, and updates are the sole responsibility of the upstream
author Jahrome907.
