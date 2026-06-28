# machin-game-demo-ropes

**5 hanging chains + breakable distance constraints + per-chain impulse keys** in [machin](https://github.com/javimosch/machin) (MFL). Pure composition on [`machin-game-demo-physics`](https://github.com/javimosch/machin-game-demo-physics): copy the `math3d` + raylib FFI + Verlet + distance-constraint solver + FlyCam verbatim, then add **an `active` field to `Constraint`** and **one impulse helper** (`yank_particle`) for the keys.

Part of [**awesome-machin**](https://github.com/javimosch/awesome-machin). One of four sibling demos expanding the base: [cloth](https://github.com/javimosch/machin-game-demo-cloth) · **ropes** (this) · [sand](https://github.com/javimosch/machin-game-demo-sand) · [soft body](https://github.com/javimosch/machin-game-demo-softbody).

```
       1       2       3       4       5
      ● │ ● │ ● │ ● │ ● │ ● │ ● │ ● │ ● │ ●     ← pinned top row
      ●\│ ●\│ ●\│ ●\│ ●\│ ● ○● ●\│ ○  ●          ← chains (lengths zigzag)
      ● \● ● \● ● \● ● \● ● \● ● \● ◯    ●       ← wrecking ball on chain 4
      ●  ●  ●  ●  ●  ●  ●  ●  ●    ●    ●
      ───────── ground ──────────────────
            press 4 → ball flies into 3
```

## Why it exists

The base demo's distance constraint is *immortal* — once added, two particles are bound forever. In real ropes, links snap. This demo adds the **active flag**: a constraint starts `active = 1` (solid); the relaxation solver checks `dist > 4*rest_len` and flips `active = 0` on snap; broken constraints are skipped in subsequent solves (so the endpoints separate cleanly) and not drawn (so the visual snap is immediate).

A second small addition: a 6-mass **wrecking ball** hangs from chain 4's bottom particle via a 6-mass bracket particle — Verlet's implicit velocity lets you apply a horizontal kick by setting `p.old = p.pos - desired_velocity`, and the ball's mass-weighted collision with the next chain is what breaks it.

## Build

```bash
./build.sh                          # → ./machin-game-demo-ropes
./machin-game-demo-ropes
```

Needs `machin` **v0.48.0+**, a C compiler, **raylib**, and a display. `build.sh` vendors raylib 5.0 linux_amd64 into `vendor/` if no system raylib is installed.

## Controls

| key | action |
|---|---|
| **1 / 2 / 3** | yank chain 0 / 1 / 2 bottom particle leftward (`v = -14` units/s) |
| **4** | yank chain 3's bottom particle rightward (away from the wrecking ball) |
| **5** | yank the wrecking ball leftward (into chain 3) |
| WASD / mouse | fly camera |
| Q / E | fly down / up |
| R | reset camera |
| Esc | quit |

> Hold any of 1–5 to keep yanking each frame (continuous shake).

## How it works

### The deltas vs. the base

| delta | where | what |
|---|---|---|
| Constraint gains `active int` | top-level `type Constraint` | 1 = solid, 0 = broken |
| `phys_solve_constraints` skips broken + snaps over-stretched | copy of base solver | if `dist > 4*rest_len && active == 1`, flip `active = 0`; subsequent iterations skip it |
| `yank_particle(w, idx, dv)` helper | new | sets `p.old = p.pos - dv` — Verlet's implicit velocity becomes `dv` next frame |
| Wrecking ball | chain 4's bottom + a 6-mass particle connected to it | adds a smasher |
| HUD: solid vs broken counts | main | one number telling you how much of the rig still survives |
| Slow auto-orbit | `cam.yaw += 0.12 * dt` per frame | so all 5 chains stay visible |

### Why Verlet's `p.old = p.pos - dv` is the right shape for impulses

Verlet stores velocity *implicitly*: the next integrator step computes `vel = pos - old`, scaled by damping and accel. Setting `p.old = pos - dv` means `vel = (pos - (pos - dv)) = dv`. The integrator applies damping, which makes the impulse transform into a controllable input rather than a one-shot slap. Holding a key means "apply this impulse every frame" — a continuous shake.

### Why 4×rest_len as the snap threshold

| multiplier | behavior |
|---|---|
| 1.2× | strings would snap under any yank — useless |
| 2.0× | brittle but fun |
| **4.0×** | the hack — only a sufficiently violent shock snaps a link. Conservative enough that gentle oscillation doesn't break things; aggressive enough that an impulse breaks a chain within 1–2 frames |
| 8.0× | effectively immortal — a wrecking-ball swing can't break anything |

This is also a placeholder for what would be a real "stress" measure if you cared about material physics (a `max_force_per_link` derived from the impulse imbalance on the previous frame). The base's relaxation solver doesn't track force per link; this simple geometric threshold gets you 80% of the visual.

### Why the round-robin keymap

Chains 0/1/2 left, chain 3 right, wrecking ball (chain 4's bottom-extra) left. The pattern is "collision dynamics in pure MFL": each key yanks one endpoint left or right, so by holding 4 + 5 simultaneously you can build up angular momentum on the ball-centerline. Hold 5 alone to smush the wrecking ball into chain 3 alone.

## License

MIT
