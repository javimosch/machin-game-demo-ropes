---
name: machin-game-demo-ropes
description: Build, run, and modify machin-game-demo-ropes — 5 hanging chains with breakable distance constraints in machin (MFL). Use when working on this repo or as the reference example of an "active" flag on a Constraint plus a `yank_particle` Verlet impulse helper. Covers the substrate (math.v3/raylib FFI/Verlet/solver/FlyCam), the `Constraint.active` extension, the wrecking-ball mass-weighted collision pattern, and the 4×rest_len snap threshold heuristic.
---

# machin-game-demo-ropes

**5 hanging chains + breakable distance constraints + per-chain impulse keys** — pure composition on [`machin-game-demo-physics`](https://github.com/javimosch/machin-game-demo-physics).

> Shared game-dev substrate (raylib FFI, FlyCam, math module, build/vendoring raylib) lives in the canonical **[machin-gamedev skill](https://github.com/javimosch/machin/blob/main/skills/machin-gamedev/SKILL.md)**.

## Build & run

```bash
./build.sh                            # → ./machin-game-demo-ropes
./machin-game-demo-ropes
```

Needs `machin` **v0.48.0+**, a C compiler, **raylib**, and a display.

## Architecture

### The shared substrate

Inherited *verbatim* from the base: `math3d` (Vec3 + 11 ops), raylib FFI block (`DrawSphere`, `DrawLine3D`, `DrawGrid`, `Camera3D` cstruct, mouse/keyboard fns), Verlet integrator, distance-constraint relaxation solver, ground + sphere-sphere collision, `FlyCam`, and the `now_ms`-based fixed-timestep accumulator in `main`.

### The ropes deltas

#### 1. `Constraint` gains `active int`

```
type Constraint struct {
    a       int
    b       int
    rest_len float
    active  int       // 1 = solid, 0 = broken
}
```

`constraint_new` initializes `active = 1`. `phys_solve_constraints`:
- skips `c.active == 0` (broken links just don't constrain anything)
- inside the `active == 1` branch checks `dist > 4*rest_len` and flips `c.active = 0` if true (snap)
- continues to do the relaxation step for the surviving solid constraints

`main`'s draw loop skips drawing broken constraints, so the chain visually snaps when a link breaks.

#### 2. `yank_particle(w, idx, dv)` — the Verlet impulse shape

```
yank_particle(w, idx, dv) (nw) {
    nw = w
    p := nw.particles[idx]
    p.old = v3_sub(p.pos, dv)   // velocity will be `dv` next integrator step
    nw.particles[idx] = p
}
```

Verlet's implicit-velocity shape is `vel = pos - old`. Setting `old = pos - desired_velocity` gives `vel = desired_velocity` for one integration step, after which damping kicks in. Holding a key calls `yank_particle` every frame → continuous shake.

#### 3. The wrecking ball

A 6-mass `Particle` is attached by a constraint to chain 4's bottom particle. Its higher mass means it carries more momentum in every collision, multiplying the break-incentive on the neighbouring chain.

```
chain4_bottom := bottoms[4]
w, ball_idx := phys_add_particle(w, w.particles[chain4_bottom].pos, 0.8, 6.0, 0)
w = phys_add_constraint(w, chain4_bottom, ball_idx)
bottoms = append(bottoms, ball_idx)  // [5] = wrecking ball
```

### Patterns worth copying

- **The "active" extension to a long-lived struct.** `Constraint.active` is one int — but it's the difference between "this is a constraint for the rest of time" and "this is a constraint until something breaks".
- **Apply external impulses through Verlet's implicit velocity, not as raw position kicks.** `p.old = v3_sub(p.pos, dv)` is the right shape. The damping takes care of the rest. A raw position kick (`p.pos = p.pos + dv`) interacts badly with the relaxation solver.
- **Snap by stretch, not by force.** The base doesn't track per-link force, so any "strength" heuristic is approximate. `dist > 4*rest_len` is good enough for visual feedback; replace it with a force-based threshold if a follow-on demo wants material physics.
- **Heavy particles disrupt neighbour chains.** mass=6 in `phys_collide_spheres` means the ball's `off` displacement is the same but it has plenty of momentum to keep pushing. Pair this with tight per-chain impulse keys for chain destruction.

## Modifying

- **Snap threshold**: change `4*rest_len` in `phys_solve_constraints` — multipliers closer to 1 are brittle, much above 8 are effectively immortal.
- **Yank strength**: `strength := 14.0` near the top of `main`'s loop. Heavier hold or a softer value gives different demos.
- **Chain layout**: `positions[]` controls X position; `lengths[]` controls segments (more = lower bottom); the right-most chain always carries the ball.
- **Number of chains**: add `positions[i]` and `lengths[i]` + extend the `i := 0 while i < 5` block. Key bindings inside `main` are numbered 49–53 — extend with 54, 55 etc.
- **Auto-orbit speed**: `cam.yaw += 0.12 * GetFrameTime()` — smaller = slower sweep, 0 = user-paced only.

## Future directions

- **Material thresholds** — replace `4*rest_len` with a per-constraint `max_force` and set `c.active = 0` when integration-time acceleration exceeds it.
- **Selective re-tie** — mid-game "re-tie" by `nw.constraints[i] = c` with `c.active = 1` again.
- **Multi-ropes**: attach two particles to two distinct hands via temporary constraints; solve for the hand's pose (this is a tactile-positioning demo).
- **Sound** — play a snap sound (raylib audio via the gamedev skill) when a constraint breaks. The skill's `cstruct Sound {}` is the right primitive.
