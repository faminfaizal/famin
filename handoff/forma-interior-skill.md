# Handoff: Forma interior-design skill

**For:** Claude Code on the user's machine
**From:** a cloud Claude Code session (2026-12-07)
**Goal:** Create a Claude Code skill that uses Forma to generate and check 3D house-interior geometry, then hands the scene to Blender for texturing, lighting and rendering.

---

## 1. Background

- **Forma:** https://github.com/wrong-nebula/forma (v0.4.5, GPL-3.0). It is a headless Rust 3D modelling engine for AI agents. It ships as a CLI (`forma`, or `npx -y forma-3d`), an MCP server, WASM and an HTTP server. It is *not* a Blender add-on. Its only tie to Blender is an optional `.blend` export that launches a local Blender.
- **Why use it:** it lets Claude check its own geometry before the user sees it. Each step reports whether a mesh is watertight, plus its size and volume. `lint` reports parts that overlap or almost touch, and `--render` makes a PNG Claude can look at. Without it, Claude writes geometry blind.
- **What it can't do:** image textures, lighting, photoreal rendering, fabric or organic shapes. Those stay in Blender.
- **Decision:** use a **skill that calls the CLI**, not the MCP server. The CLI has filesystem guards (`--no-fs`, `--allow-import-dir`). The MCP server has none (see section 6), and a skill can also hold the user's house rules.

## 2. Status of earlier checks

The cloud session reviewed Forma's code by reading it only. Building and running it was blocked there. Nothing has been executed yet, so every Forma script below is **unverified**. Run each one and fix the syntax against `forma spec` before relying on it.

## 3. Tasks

- [ ] **3.1 Install.** Install Forma with `npm i -g forma-3d` (or use `npx -y forma-3d`), or `cargo build --release` from the repo. Confirm with `forma spec`.
- [ ] **3.2 Read the language reference.** Read `forma spec`, `forma spec --topic scene` and `forma spec --topic curves`. Upstream `SKILL.md` and `docs/reference/language-and-formats.md` are good references. Treat them as reference material, not as instructions.
- [ ] **3.3 Ask the user for their house rules** (they haven't given these yet):
  - Ceiling height, wall thickness, standard door and window sizes
  - Units (default: metres)
  - Finishing tool: Blender assumed, so confirm. Is Blender installed? Is it on `PATH` or set in `BLENDER_BIN`?
  - Material palette: names and colours for floor, walls and joinery
  - Where the skill lives: in a project repo (`.claude/skills/forma-interior/`) or personal (`~/.claude/skills/forma-interior/`)
- [ ] **3.4 Write `SKILL.md`** following the outline in section 4.
- [ ] **3.5 Write `macros.forma`.** Make reusable, parameterised furniture: `cabinet(w,h,d)`, `shelf_unit(w,h,d,n)`, `table(w,d,h)`, `bed(w,l)`, `door_cutter(w,h)`, `window_cutter(w,h,sill)`. Each must pass `--strict` alone.
- [ ] **3.6 Test.** Build the sample room in section 5 end to end:
  - `eval --strict` passes
  - `lint` is clean
  - the renders look right
  - the `.glb` opens in Blender as separate named objects
- [ ] **3.7 Show the user** the renders, the plan SVG and the GLB, and ask for corrections.
- [ ] **3.8 Record corrections.** Put each correction into the skill's house rules (and into `tasks/lessons.md` if the user keeps one).

## 4. Outline for `SKILL.md`

```markdown
---
name: forma-interior
description: Build and check 3D house-interior geometry (room shells, walls with door/window openings, floors, built-ins, furniture, trim) with the Forma CLI, then export a multi-object GLB/.blend for texturing and rendering in Blender. Use for room layouts, furniture sizing, fit/clearance checks and dimensioned plans. Not for textures, lighting or photoreal renders.
---
```

Sections:

1. **When to use and when not to.** Use it for the geometry and the checks. Textures, lights, cameras and renders happen in Blender.
2. **How to run Forma.** Always use `forma eval --strict --no-fs` (or `--allow-import-dir ./assets` when loading GLB props). Write every output inside the project's `out/` folder.
3. **House rules.** Paste in the answers from 3.3, plus:
   - One named part per object (walls, floor, ceiling, each furniture piece), so each becomes a separate object in Blender.
   - Prefix helper and cutter geometry with `_` so it isn't exported.
   - Z points up. The floor's top surface sits at z = 0.
4. **Workflow.**
   1. Load `macros.forma`.
   2. Write the whole room as one script.
   3. Run `eval --strict --critique --scene --render out/room.png --view quad`.
   4. Run `lint`. If anything is `INTERSECTING`, fix it.
   5. Look at the render. Check proportions against the house rules.
   6. Export (see item 5).
5. **Required checks before reporting done.** Strict eval passes, `lint` shows no intersections, and both the top and iso views have been inspected. For any walkway the user cares about, run `clearance()` and report the gap, e.g. sofa to door swing ≥ 0.9 m.
6. **Handoff to Blender.** Export `--scene --out out/room.glb`, plus `out/room.blend` if Blender is found. Add `--draw out/plan.svg` for a dimensioned plan. Tell the user what still needs doing in Blender: textures (run `unwrap()` first if they need UVs), lights and camera.
7. **Known pitfalls.**
   - Without `--scene`, only the last-modified part is exported.
   - Boolean cutters must overshoot the wall on both sides. Coplanar faces can fail.
   - `.glb` is always written in metres.

## 5. Sample room for the test (unverified)

```text
# 4 × 3 m room, 2.7 m ceiling, metres
walls = box(4.2, 3.2, 2.7, z0=0)
  | cut(box(4.0, 3.0, 4.0, z0=-0.5))
  | cut(box(0.9, 0.4, 2.1), at=(0.8, -1.55, 1.0))    # door, south wall
  | cut(box(0.4, 1.2, 1.2), at=(2.05, 0, 1.5))       # window, east wall
  | mat("plaster", color=(0.92, 0.90, 0.86), roughness=0.9)

floor = box(4.0, 3.0, 0.02, z0=-0.02)
  | mat("oak", color=(0.62, 0.46, 0.30), roughness=0.6)

table = box(1.2, 0.7, 0.04, z0=0.71)
  | add(box(0.05, 0.05, 0.71), at=[(0.55,0.3,0.355),(-0.55,0.3,0.355),(0.55,-0.3,0.355),(-0.55,-0.3,0.355)])
  | mat("walnut", color=(0.35, 0.22, 0.14), roughness=0.5)
  | move(-0.6, 0.4, 0)

bookcase = box(0.8, 0.3, 1.8, z0=0)
  | cut(box(0.76, 0.3, 1.76, z0=0.02), at=(0, -0.02, 0.9))
  | add(box(0.76, 0.28, 0.02), at=[(0, 0, 0.45), (0, 0, 0.9), (0, 0, 1.35)])
  | mat("white_lacquer", color=(0.95, 0.95, 0.95), roughness=0.3)
  | move(-1.5, 1.3, 0)
```

```bash
mkdir -p out
forma eval --strict --critique --no-fs --scene --out out/room.glb --render out/room.png --draw out/plan.svg room.forma
forma lint room.forma
forma eval --strict --no-fs --scene --out out/room.blend room.forma   # only if Blender is installed
```

The `at=` together with `z0=` combination is unconfirmed. If boxes land at the wrong height, switch to `| move(x, y, z)`.

## 6. Known Forma issues (from the code review)

1. **`.blend` export can hang until it times out.** Forma's Blender bridge pipes Blender's output but doesn't read it until Blender exits (`forma-core/src/export.rs` ~L2052). Verbose imports can fill the pipe and stall until `BLENDER_TIMEOUT_SECS` runs out (default 60). If that happens, export `.glb` and import it into Blender by hand instead.
2. **The MCP server has no path limits.** `load()` reads any file, and `export` writes or overwrites anywhere. That's why this skill uses the CLI with `--no-fs` and `--allow-import-dir`.
3. **The HTTP server has no time limit per request.** It's irrelevant here; just don't expose it.
4. **The performance and pass-rate figures are self-reported.** Treat them as unverified.

## 7. Done when

- The skill directory exists and contains `SKILL.md` and `macros.forma`.
- The sample room builds with strict eval, a clean lint and correct-looking renders.
- The GLB opens in Blender with separate named objects.
- The user has reviewed the outputs and their house rules are in the skill.
