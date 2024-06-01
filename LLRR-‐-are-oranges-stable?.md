LLRR with a perturbation causes the growth of a disc. These seem quite robust and stable but is that always true, or do they deform when they get large? See the other wiki pages for related experiments and thoughts.

### Experiment 1:

Try to measure this directly. Run very large oranges. Measure their eccentricity.

#### Run 1:

Commit d7c83cc (HEAD -> orange_instability, origin/orange_instability) Parameters for very large oranges.

At 9 trillion steps (~24hr)
- Original center: 6000, 6000
- Measured: left = 649, right = 11402, top = 641, bottom = 11394
- Calculated: width = 10753, height = 10753, new center = 6026, 6018
- Shows significant drift from original position but still seems circular.

![image](https://github.com/timhutton/turmite-trajectories/assets/647092/22cbda63-e173-4fc2-8211-8f06c520a504)
![image](https://github.com/timhutton/turmite-trajectories/assets/647092/db7f7e00-d906-45e1-a52b-82181f0ca9bb)

White circle: centered at 6000, 6000 (and too big). Blue circle: centered at 6026, 6018 (and slightly too small).

#### Run 2:

Continuation of run 1 until 12.9 trillion steps. Analysis by analyse_bitmaps.cpp at commit a99080c (HEAD -> orange_instability, origin/orange_instability) Measured centroid. Moved LLRR-specific code out of bmp_io.h

Measured centroid at 6025, 5987

![image](https://github.com/timhutton/turmite-trajectories/assets/647092/4e64d49a-8fea-403f-9c46-0c680e41cb82)


### Effort:

Try to understand the causes of disc growth. Find something to measure that will tell us if these causes apply to the same extent at larger sizes.

Compared to a usual random walk on a grid, paths on a Truchet tiling appear as if repelled by the boundary. Thus the turmite will spend more time moving around inside the orange than growing it, compared to a random walk. But how to quantify this and decide what it tells us about instability?