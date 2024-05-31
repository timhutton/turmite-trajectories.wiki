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

### Effort:

Try to understand the causes of disc growth. Find something to measure that will tell us if these causes apply to the same extent at larger sizes.

Compared to a usual random walk on a grid, paths on a Truchet tiling appear as if repelled by the boundary. Thus the turmite will spend more time moving around inside the orange than growing it, compared to a random walk. But how to quantify this and decide what it tells us about instability?