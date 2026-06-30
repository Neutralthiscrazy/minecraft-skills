# Minecraft Skills (by Neutralthiscrazy)

> ## ⚠️ DEPRECATED — 2026-06-30
>
> This curated 5-of-13 wrapper is **no longer the recommended install path**
> for Minecraft development skills. Use the upstream repository directly:
>
> ```bash
> # install command end-users should run now
> npx skills add Jahrome907/minecraft-agent-skills -g -a <claude-code|opencode|codex>
> ```
>
> The upstream
> [`Jahrome907/minecraft-agent-skills`](https://github.com/Jahrome907/minecraft-agent-skills)
> is actively maintained (13 skill bundles including a Forge 1.20.1 lane
> added in upstream PR #9 on 2026-06-29) and covers the full Minecraft
> dev surface — server-admin, world-generation, world-edit, essentials-ops,
> imagegen, resource-pack, commands-scripting, ci-release, plus the 5 that
> this wrapper used to curate.
>
> FunPay wizard (`/opt/docs-site`) already routes users to upstream.
>
> **This repo is kept for historical reference only.** Last HEAD
> (`5593e8c`) snapshot 18 vendored files matching upstream as of
> 2026-06-30. It will NOT be re-synced or maintained.
>
> ---
>
> ### Quick install (deprecated — see warning above)
>
> ```bash
> # Claude Code
> npx skills add Neutralthiscrazy/minecraft-skills -g -a claude-code -y
>
> # OpenCode
> npx skills add Neutralthiscrazy/minecraft-skills -g -a opencode -y
>
> # Codex
> npx skills add Neutralthiscrazy/minecraft-skills -g -a codex -y
> ```

A single-command installer for a **carefully curated set of 5 Minecraft
development skill bundles** — each bundle ships the full upstream subdir
tree (`SKILL.md` + `references/*.md` + `scripts/*.sh|mjs`) for **18 vendored
files** total — vetted for zero content overlap. Vendored from
[Jahrome907/minecraft-agent-skills](https://github.com/Jahrome907/minecraft-agent-skills)
(MIT-licensed) so NeutralBeats API-key buyers get a focused MC dev toolkit
with lint-grade validators and reference cheat-sheets, without sifting
through 13 related-but-overlapping upstream skills.

## Install

```bash
# Claude Code
npx skills add Neutralthiscrazy/minecraft-skills -g -a claude-code -y

# OpenCode
npx skills add Neutralthiscrazy/minecraft-skills -g -a opencode -y

# Codex
npx skills add Neutralthiscrazy/minecraft-skills -g -a codex -y
```

A single command installs **5 skills** into `~/<agent>/skills/` — one per
subdirectory of this repository.

## Vendored skills

| Skill (directory) | What it covers | Why we picked it |
|---|---|---|
| `minecraft-plugin-dev` | Paper/Bukkit/Spigot server plugins (Java/Kotlin), with Paper-specific enhancement APIs, Adventure text, Vault integration, plugin.yml | Survey's (a) — server-side plugin development |
| `minecraft-modding` | Fabric + NeoForge modding: blocks/items/entities, recipes, commands, GUIs, datapack-style data-gen, Mixin patterns | Survey's (b) — cross-platform mod dev |
| `minecraft-multiloader` | Architectury-based cross-platform mods targeting NeoForge + Fabric simultaneously | Distinct methodology from single-platform modding |
| `minecraft-datapack` | JSON datapacks: `.mcfunction`, advancements, predicates, loot tables, item modifiers, recipes, tags | Disjoint from `.jar` mod paths |
| `minecraft-testing` | NeoForge GameTests + Fabric game tests + JUnit 5 + MockBukkit for Paper plugins | Orthogonal methodology skill |

## What we did NOT include (and why)

The upstream Jahrome907 bundle ships 13 skills. To avoid content overlap, we
**dropped 8 skills** that would have produced redundant coverage:

| Dropped | Reason |
|---|---|
| `minecraft-essentials-ops` | SUBSET of `minecraft-plugin-dev` (EssentialsX-specific patterns only). Subsumed by plugin-dev. |
| `minecraft-worldedit-ops` | SUBSET of `minecraft-plugin-dev` (WorldEdit API integration only). Subsumed by plugin-dev. |
| `minecraft-server-admin` | PARTIAL subset of `minecraft-plugin-dev` (server ops overlap with plugin dev lifecycle). |
| `minecraft-ci-release` | Niche: GitHub Actions for tagged mod builds. Buyers who need it pick it standalone. |
| `minecraft-imagegen` | Niche: requires host with image-gen capability (Codex-only by default). |
| `minecraft-resource-pack` | Asset authoring only (textures/models), not code-related. |
| `minecraft-commands-scripting` | DEEPER than `minecraft-datapack` (only covers `.mcfunction` commands). Picked but optional — keep next to datapack only if you do heavy datapack work. |
| `minecraft-world-generation` | DEEPER than `minecraft-modding` (custom biomes/dimensions). Picked but optional. |

If buyers need any of the dropped skills, Jahrome907's full bundle is one
`npx skills add Jahrome907/minecraft-agent-skills -a <agent>` install away.

## Layout

```
.
├── LICENSE                  # MIT (wrapper repo)
├── ATTRIBUTIONS.md          # upstream credits + license reproduction
├── README.md               # this file
└── 5 vendored skill bundles (18 files total, byte-identical to upstream HEAD):
    ├── minecraft-plugin-dev/
    │   ├── SKILL.md
    │   ├── references/runtime-patterns.md
    │   └── scripts/validate-plugin-layout.sh
    ├── minecraft-modding/   (Forge 1.20.1 lane restored 2026-06-30)
    │   ├── SKILL.md
    │   ├── references/{common-patterns, fabric-api, forge-1.20.1-api, neoforge-api}.md
    │   └── scripts/check-build.sh
    ├── minecraft-multiloader/
    │   ├── SKILL.md
    │   ├── references/architectury-reference.md
    │   └── scripts/check-version-sanity.sh
    ├── minecraft-datapack/
    │   ├── SKILL.md
    │   ├── scripts/jq-shim.mjs
    │   └── scripts/validate-datapack.sh
    └── minecraft-testing/
        ├── SKILL.md
        ├── references/test-layouts.md
        └── scripts/validate-test-layout.sh
```

Each `<name>/` is the canonical skill bundle published by
[Jahrome907](https://github.com/Jahrome907/minecraft-agent-skills) under MIT
license — vendored byte-identical with upstream HEAD at the time of the
most recent `Re-syncing with upstream` (see `ATTRIBUTIONS.md`). Updated
upstream contents propagate via Jahrome907's repository; we sync here
periodically. Run individual scripts directly (e.g. `bash
~/.claude/skills/minecraft-plugin-dev/scripts/validate-plugin-layout.sh`)
to lint a project.

## Author

Maintained by **Neutralthiscrazy** (NeutralBeats — FunPay API key marketplace,
<https://docs-key.neutralbeats.com>).

This is a packaging/repository layer for installation convenience. Skill
content quality, correctness, and updates are the responsibility of the
respective upstream authors.

For bugs in the vendored `SKILL.md` content, please open an issue
**upstream** at <https://github.com/Jahrome907/minecraft-agent-skills/issues>
so the fix can benefit all consumers (including this packaging layer).
