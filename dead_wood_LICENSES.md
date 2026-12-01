# dead_wood asset sources and licenses

**TO BE COMPLETED BY THE REPOSITORY OWNER BEFORE PUBLISHING.**

`dead_wood.usda`, `dead_wood_mesh.usda` and everything in `dead_wood/` are derived (by
`AgiSIM/scripts/build_dead_wood.py`) from a third-party delivery: a Gaussian-splat reconstruction of a forest
plot (3DGS PLY, 15 M Gaussians, spherical harmonics degree 3) plus a bare-earth ground mesh, an object mesh
(trunks, dead wood, rocks) and a vegetation disc mesh in the same frame. The conversion changes only the file
format (PLY -> USD), selects Gaussians (6M/3M subsets defined by the delivery's own compressed files) and moves
the frame; it adds no other content.

The licence, copyright holder, attribution text and any usage restrictions of that delivery are **not recorded
here and must not be assumed**. Fill in before pushing:

| Item | Value |
|---|---|
| Copyright holder / creator | _to fill in_ |
| Capture (date, method) | _to fill in_ |
| Licence (SPDX id or terms) | _to fill in_ |
| Attribution required (text) | _to fill in_ |
| Redistribution allowed (public repo?) | _to fill in_ |
| Restrictions (e.g. non-commercial, research only, embargo) | _to fill in_ |

Provenance kept locally (not pushed): the untouched delivery is under `isaac_envs/archive/dead_wood_sim/`
(gitignored); `dead_wood/build_manifest.json` lists the SHA-256 of every source PLY used for the build.

Note: the splat (the shipped 6M subset as well as the full 15M model) shows the surroundings of the plot,
including nearby buildings; check that publishing them is covered by the licence and by any privacy
requirements of the capture site.
