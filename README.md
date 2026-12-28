# Expedition World Studio

**Four Roblox visual-development workflows, one agent skill.**

Expedition World Studio is a free, independently assembled integration of existing
specialist tools. It is designed for AI coding agents that support SKILL.md workflows,
Blender, and Roblox Studio. This repository is not affiliated with Roblox or the
upstream authors. No paid API is required for the included offline preparation
and local workflows; optional tools may have their own dependencies or charges.

| Track | What it does |
|---|---|
| Map | Environment design, terrain, composition, traversal and layout validation |
| Graphics | Lighting, atmosphere, PBR materials and texture validation |
| VFX | Layered VFX authoring, flipbooks, animation sync, previsualization and review |
| Swords | Reference-first fictional fantasy game art, Blender model and Roblox import candidates |

The unified skill extracts only the selected module. All three original map,
graphics and VFX module archives retain their original bytes. The sword module
preserves both pinned upstream workflows, with a public generic image-reference
template rather than the project's unreleased concept catalog. Game assets and
the private game project are not included.

## Install (Windows)
1. Download [Expedition World Studio v1.0.0](Expedition-World-Studio-v1.0.0-public.zip) (click Download raw file) and extract the ZIP.
2. Copy the entire `expedition-world-studio` folder into your agent's actual skills
   directory (for Codex, commonly `%USERPROFILE%\.agents\skills`).
3. Open a new chat in your approved game workspace.
4. Invoke the skill explicitly, choosing the track you need.

Example:
```text
Use $expedition-world-studio in swords mode. Turn the attached approved fantasy
game-art reference into an editable Blender model and a local Roblox import
candidate. Compare multiple angles, preserve the original art direction, and
verify the exported asset. Do not publish or upload.
```

Offline source verification from the skill folder:
```bash
python scripts/modules.py verify
```
Full original and integration checks (requires relevant Python dependencies,
Node and FFmpeg):
```bash
python scripts/selftest.py
```

## Evidence and limitations
The development bundle passed 34/34 original module tests and 16/16 integration
checks: archive integrity, selective extraction, shared-project preparation,
original backend regression, source provenance, synthetic silhouette and color
tests, and refusal to overwrite local edits. The public build replaces only the
unreleased sword concept catalog with a generic brief; the backend code is
unchanged. The downloadable ZIP contains the complete QA reports; public-build verification also passed all 34 original tests and 16 integration checks.

No end-to-end Sword Studio import has been verified in Roblox Studio yet.
Offline checks do not prove final appearance, gameplay, frame rate, or exact
reference matching. Review the actual model in Studio. Some upstream workflows
require optional dependencies; do not automatically enable external upload,
paid services, or discontinued compute routes.

## Credits and licensing
Expedition World Studio is an integration, not a claim of original authorship of
the upstream projects. Original terms and license notices are inside the module
archives. This bundle is free; do not resell or include restricted upstream
skills in a paid bundle. The combined distribution is not uniformly MIT.

- [Roblox World Builder](https://github.com/benigeci/roblox-world-builder) — Udvari Dániel László, MIT.
- [SyphoDev Roblox AI Skills](https://github.com/SyphoDev-yt/roblox-ai-skills) — map prover, texture generator and Roblox 3D model; free own-project/commercial-game use, restricted paid redistribution. Source attribution: [SyphoDev YouTube](https://www.youtube.com/@SyphoDev).
- [AstraBlox](https://github.com/Astrablox/astrablox) — lighting and atmosphere, MIT.
- [KanzeroG Roblox VFX Animation](https://github.com/KanzeroG/roblox-vfx-animation) — MIT.
- [rxz Roblox VFX v2](https://github.com/1nird/roblox-vfx-v2) — free license; preserve attribution and license, no resale.
- [VFXmith](https://github.com/Frxctured/roblox-vfxmith) — Frxctured, MIT for the original tool and catalogue. Third-party gallery assets and external packs are excluded.
- [Blender Game Skills](https://github.com/majidmanzarpour/blender-game-skills) — Majid Manzarpour, MIT.

Pinned sources are recorded in each module's BACKENDS.json or SOURCES.json.
The upstream licenses remain authoritative; see THIRD_PARTY_NOTICES.md.
