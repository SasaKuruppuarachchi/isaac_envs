# dead_wood: Gaussian-splat forest with lidar and collision meshes

AgiSIM environments `DEAD_WOOD` (`../dead_wood.usda`) and `DEAD_WOOD_MESH` (`../dead_wood_mesh.usda`), built by
`AgiSIM/scripts/build_dead_wood.py` from a third-party delivery (licence: see `../dead_wood_LICENSES.md`, to be
completed before publishing). A boreal forest plot with standing trunks, dead wood, rocks and dense understory on
a slope (about 7 m of relief within 20 m of the spawn).

## Files

| File | Content |
|---|---|
| `dead_wood_splat_6M.usdz` | Gaussian splat, `ParticleField3DGaussianSplat`, 5,996,903 Gaussians, SH degree 3, float32 (as rendered by Isaac Sim 6 RTX). The Gaussians of the delivery's 6M subset (largest opacity x footprint within 60 m of the capture walk), taken at full precision from the full 15M model. |
| `dead_wood_hard.usdc` | HARD meshes: `ground` (bare earth, 0.20 m grid, 254k triangles), `objects/trunks` (74), `objects/dead_wood` (11 pieces), `objects/rocks` (73, provisional); triangle-mesh colliders; plus an invisible `CatchFloor` collider 10 m below the lowest ground. |
| `dead_wood_soft.usdc` | SOFT mesh: `vegetation`, 2.27 M discs (one quad per vegetation Gaussian, grown by 6 cm as a stand-in for the beam footprint); no collision. |
| `build_manifest.json` | Build report: Gaussian subset match, mesh counts, spawn column, SHA-256 of the source PLYs. |

Vertex colours: ground = where its height came from (brown splat, blue lidar + offset, sand splat gap fill, red
unmeasured fill); objects by class; discs carry their Gaussian's colour.

## Frame and spawn

The delivery frame (metres, Z up) is translated so that the spawn column (17.5, -1.5) is at the origin and its
ground (z = 1.697) at z = 0. The spawn has open sky above (no canopy discs within 1.5 m), the nearest trunk 3.6 m
away and 0.3 m of ground relief within 1 m. The forest extends mainly towards -X; the ground mesh covers
x -52.6..18.4, y -36.0..35.6 (world). Ground z within ±12 m of the spawn: -3.6..0.5 m.

## Sensor split

The delivery intends: cameras see only the splat, the lidar only the meshes, physics only the hard meshes.

* Meshes carry `primvars:hideForCamera = 1`: RTX cameras do not render them, the RTX lidar still hits them.
* Isaac Sim 6.0.1 offers no lidar-only switch for Gaussians: `hideForCamera` on a `ParticleField` hides it from
  cameras **and** the lidar, and the other per-prim render flags change nothing for the lidar. Hence two worlds:
  * `DEAD_WOOD`: cameras see the splat; the lidar sees the meshes **and** the Gaussians (23 % of the returns
    over 12 poses, 60 % of those more than 0.25 m from any mesh; 12 % of the mesh returns are hidden behind
    Gaussians). In sim flights this made AGIptive-LIOM about 5x noisier (9-10 cm vs 2 cm RMS) and raised planner
    failures from 5 % to 17-22 %. Needs motion BVH off (8_agipix.py does that for `DEAD_WOOD`).
  * `DEAD_WOOD_MESH`: no splat; the lidar sees exactly the meshes (the delivery's lidar model); cameras show the
    meshes in their delivery colours.

## Rebuild

```bash
python3 scripts/build_dead_wood.py --raw <isaac_envs>/archive/dead_wood_sim --splat 6M
python3 scripts/dead_wood/dead_wood_gt.py --out-dir <dir>      # AGVOXEL1 ground-truth maps
```

`--splat 3M` and `--splat 15M` (two files of 7.5 M Gaussians, 1.77 GB each) build the other densities.
