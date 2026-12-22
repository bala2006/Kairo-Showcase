# KAIRO

**An open-world samurai sandbox in development, built solo on a custom engine with AI as a collaborator.**

![KAIRO free-roam gameplay by the sakura river](media/hero-river.jpg)

- **Status:** pre-alpha vertical slice
- **Platform:** Windows PC
- **Engine:** custom C++20/Vulkan runtime and Rust editor (Game Studio)
- **Developer:** solo developer, first game, AI-assisted

> Every image in this README is an actual capture from the running KAIRO Windows build. No concept art or mockups are presented as gameplay.

**Jump to:** [Vision](#vision) · [Story and setting](#story-and-setting) · [Gameplay](#gameplay) · [Current build](#current-build) · [Engine](#game-studio-the-engine) · [Workflow](#how-im-building-kairo) · [3D asset workflow](#3d-asset-workflow) · [Meshy proposal](#meshy-ai-builder-partnership-proposal)

---

## Vision

**KAIRO is planned as a grounded, open-world samurai sandbox in a fictional region inspired by early-Edo Japan.**

The long-term goal is a living society. A masterless warrior enters a region shaped by lords, local law, trade, reputation and human relationships. The player can make a living, explore, train, fight, protect people, pursue criminals or become an outlaw. The world should remember those choices.

The design pillars are:

- **Freedom with consequences**: lawful and unlawful paths are both valid, and choices should matter over time.
- **Grounded Japan**: period-inspired setting, tools and institutions rather than fantasy powers.
- **A human world**: NPCs with roles, routines, relationships and imperfect knowledge.
- **Meaningful economy**: goods that are produced, moved, sold and consumed.
- **Martial skill**: readable, responsive third-person combat.
- **Independent identity**: an original world, built from the ground up on a custom engine.

This is a long-term solo project. The playable build is the action-and-exploration foundation for that vision, not a finished living-world simulation.

## Story and setting

The current setting concept is the **Land of Akitsuki**, an original region inspired by early-Edo Japan. The working time period is roughly 1650 to 1670. The player character is **Kairo**, a masterless warrior making his way through a society of villages, temples, castles, harbours and mountain passes.

The intended experience is a sandbox first: travel on foot, horseback or by water; practise swordsmanship; take work; trade; build relationships; and live with the consequences of how those choices affect other people.

**Story Mode is not implemented.** The current build focuses on free roam and action systems. An authored campaign is planned for later.

## Gameplay

### Available in the current local build

- **Third-person free roam**: walk, run, sprint, jump, swim and dive across a sakura-lined river valley, village streets, training grounds and surrounding terrain.
- **Mounted travel, in progress:** mount and dismount, ride and gallop. The current native test covers a 10.10 m ride and remount; persistent stabling and transport systems are not implemented.
- **Katana combat**: slash, combo attacks, iai draw, whirlwind and rising dragon attacks, plus dodge roll, hit-stop and attack effects, tested against training dummies.
- **World interaction:** enterable buildings and a tree-damage prototype. Tree damage is in progress and resets when the game restarts. Native checks found no blocked entrances among the current 142.
- **Navigation and HUD**: a full 2D/3D province map, a local minimap, health, power and stamina meters.
- **Opening presentation**: a skippable 60-second real-time in-engine opening cinematic built from 31 shots across ten environments, flowing into a live main menu with music and sound effects.
- **Audio:** positional foley, weather-aware ambience and music are implemented. Listening review across weather changes is still open.

### In design, not yet built

The wider living-world layer is still ahead: NPC schedules, dialogue and relationships; trade, property and economy; law, crime, evidence and reputation; quests and factions; inventory and equipment; persistent world state and multi-slot saves; and the authored story campaign.

The build is an expanded **in-progress vertical slice**. The full P0/P1 release acceptance matrices have not been run.

## Current build

**Latest documented local verification (December 12, 2026):**

| Check | Result |
|---|---|
| Native gameplay and physics checks | **167 / 167 passed** |
| Native building entrance checks | **142 entrances checked, 0 blocked** |
| Playable build | Windows PC, local development build; not yet publicly released |

### In-game screenshots: free roam

These captures are from the real free-roam build, including its HUD and minimap.

| | |
|:--:|:--:|
| ![Kairo riding a horse along the village road](media/mounted-travel.jpg) | ![Kairo crossing the river](media/swimming.jpg) |
| **Mounted travel**: ride and gallop through the village | **Swimming**: cross the river on foot |
| ![Kairo sprinting through a village street](media/village-sprint.jpg) | ![Kairo performing a katana slash at the training grounds](media/katana-slash.jpg) |
| **Sprint**: village streets and lantern-lit paths | **Katana: slash**: training-ground combat |
| ![Kairo performing an iai draw attack](media/katana-iai.jpg) | |
| **Katana: iai**: fast draw attack with cinematic framing | |

The FPS and frame-time readouts visible in some HUD captures are from the capture machine and are not a performance benchmark.

### In-game screenshots: maps

| | | |
|:--:|:--:|:--:|
| ![KAIRO province map in 2D](media/map-2d.jpg) | ![KAIRO province map in 3D](media/map-3d.jpg) | ![KAIRO local map](media/map-local.jpg) |
| **Province map (2D)**: Land of Akitsuki | **Province map (3D)**: tilted relief view | **Local map**: nearby roads, river and buildings |

---

## Game Studio: the engine

KAIRO runs on Game Studio, a Windows engine developed alongside the game. The editor uses Rust with egui/eframe. The runtime uses C++20 and Vulkan. Game Studio is not built on a commercial game engine. It uses open-source libraries including GLFW, VMA, Jolt, Box2D, EnTT, Lua, Recast/Detour, miniaudio, glTF and meshoptimizer.

### Implemented today

- **Rendering:** indexed meshes, GGX PBR materials with normal/metallic-roughness/occlusion/emissive maps, toon/unlit materials, alpha modes, fog, particles, directional shadow map with PCF, up to 32 local point/spot lights per scene, optional HDR, filmic tone mapping, bloom, LODs, quality tiers.
- **Animation:** baked GLB skins, keyframed transforms, crossfades, locomotion state selection, two-bone IK, GPU deformation for KAIRO's character rigs.
- **Simulation:** fixed-step 60 Hz runtime, Jolt 3D physics and Box2D, terrain and collision queries, character controllers, navigation with Recast/Detour, sensors and triggers.
- **Scripting and HUD:** bounded Lua gameplay scripting, HUD bars/labels/buttons, numeric persistence.
- **Audio:** music, positional effect slots and mix control via miniaudio.
- **Editor:** project open/create, scene outliner and inspector, undo/redo, native preview, scene camera, animation timeline scrubbing, asset catalog, model placement, HUD canvas, and an MCP tool interface for agent-assisted scene work.
- **Asset pipeline:** Rust tools cook GLB/terrain/scene sources into KAIRO runtime packs; Blender and Python tools support the authoring side.

### Honest limits

Game Studio is an expanded prototype, not a production-ready engine. It lacks prefiltered HDR image-based lighting, cascaded sun shadows, local-light shadows, advanced batching, general animation graphs, root motion, retargeting, large-world streaming, full save snapshots and a complete ECS lifecycle. The editor viewport, UI accessibility and audio playback still need broader validation.

## How I'm building KAIRO

I am a solo developer building my first game. I use AI tools for coding, diagnostics, documentation and asset-pipeline experiments. I also use them while developing the custom engine.

What that looks like in practice:

- **I direct the design, scope and decisions**, with AI agents acting as coding, analysis and review collaborators.
- **The asset pipeline is scripted and measured:** Python/OpenCV/SciPy fitting, Sculta procedural solids, Blender scripts, validation checks and render-based review.
- **Claims are checked against the build:** native tests, cook checks and actual in-engine captures are the evidence used here and in development.
- Each new character, outfit or environment prop still needs substantial modeling, cleanup and engine integration. That is the production bottleneck behind this Meshy proposal.

---

## 3D asset workflow

Character and prop production takes time because each model needs cleanup and testing before it can enter the game. One documented experiment is a scripted reconstruction of a character from a four-view turnaround.

| Workflow | Measured result | Limitations |
|---|---|---|
| **Procedural four-view reconstruction** using OpenCV, SciPy, Sculta and Blender | Ren.glb has one skinned mesh, 115,674 triangles and 30 joints. Silhouette IoU ranged from 83.5% to 92.0% across four views. | The score measures silhouette overlap, not identity or hidden anatomy. The model has no facial rig, LODs, cloth solver or animation clips. In-engine deformation and performance remain unverified. |

The mesh was refined by scripted vertex edits and Blender review. The workflow documents issues with seams, simplified hands and footwear, and possible layer intersections. These results are not a Meshy test.

## Why Meshy

I want to test whether Meshy can speed up base-mesh and texturing work for characters, outfits and props. Strong candidates would still go through my current cleanup, baking, rigging and engine-validation steps. I would document what works, what needs repair and what does not make it into KAIRO.

## Meshy AI Builder Partnership proposal

> **Status: application and proposal only.** KAIRO is not currently sponsored or endorsed by Meshy, and nothing below should be read as an existing partnership or approval.

I am applying to the **Meshy AI Builder Partnership** for **sponsored Meshy Pro access**. In exchange, I propose to publicly document KAIRO's development with Meshy and recognise Meshy when the game reaches public release. The final scope, cadence, wording and branding would be agreed with Meshy.

### What I would bring

- **A real production case study:** a solo developer using Meshy inside an actual custom-engine game, showing the complete workflow from generation through cleanup, baking, rigging, validation and in-engine results.
- **Public YouTube development videos:** a series of devlogs covering how Meshy is used, prompt/reference experiments, honest comparisons with other routes, mistakes, and what shipped or was rejected. The first video would demonstrate a complete Meshy-to-engine asset workflow; further videos would follow development milestones.
- **In-game sponsor recognition on public release (subject to approval):** Meshy credit and agreed wording in the game's startup/licensing screen and credits, placed according to Meshy's brand guidelines.
- **Supporting visibility:** Meshy credit in video descriptions, this showcase README and public dev updates, with clear disclosure of the sponsorship.
- **Product feedback:** structured notes from a production user on mesh quality, texturing, rigging/animation readiness and what a custom engine needs from generated assets.

### What I'm requesting

- **Sponsored Meshy Pro access** for KAIRO's development, with duration and terms agreed with the Meshy team.
- Approval of any Meshy logo, name and credit wording before it is placed in the game or on the startup screen.

### Proposed first milestones (if accepted)

1. Publish a public devlog introducing KAIRO and demonstrating the first Meshy-to-engine asset workflow.
2. Integrate a small, clearly documented batch of Meshy-assisted assets into the KAIRO build and publish the before/after results.
3. Add approved Meshy recognition to the startup/licensing screen and credits ahead of public release.
4. Continue public development videos at agreed milestones.

---

## About

KAIRO is my first game. I am developing it solo with AI tools as collaborators. It has no publisher or studio behind it.

- GitHub: [@bala2006](https://github.com/bala2006)
- Status: active development, pre-alpha vertical slice, no public playable release yet

*KAIRO is an original project. All images in this repository are captures from the current Windows build. Meshy is a third-party product and trademark of its owner. This repository is a portfolio and partnership proposal; it does not imply any present affiliation with, sponsorship by, or endorsement from Meshy.*
