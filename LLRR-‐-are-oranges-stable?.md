LLRR with a perturbation causes the growth of a disc. These seem quite robust and stable but is that always true, or do they deform when they get large? See the other wiki pages for related experiments and thoughts.

### Experiment 0:

By adding background noise before starting the turmite, we can see that oranges are not unconditionally stable. This animation shows the turmite after 10M steps, with each frame starting from a world with more noise:

![noise](https://github.com/timhutton/turmite-trajectories/assets/647092/e4fccf2f-269c-48ae-9f76-839d83bf46be)

### Experiment 1:

Try to measure this directly. Run very large oranges. Measure their eccentricity.

#### Run 1:

Commit d7c83cc (HEAD -> orange_instability, origin/orange_instability) Parameters for very large oranges.

At 9 trillion steps (~24hr)
- Original center: 6000, 6000
- Measured centroid: 6023, 5988 - has moved 26 pixels from start.
- Shows significant drift from original position but still seems circular, from visual inspection.

![image](https://github.com/timhutton/turmite-trajectories/assets/647092/22cbda63-e173-4fc2-8211-8f06c520a504)
![image](https://github.com/timhutton/turmite-trajectories/assets/647092/db7f7e00-d906-45e1-a52b-82181f0ca9bb)

White circle: centered at 6000, 6000 (and too big). Blue circle: centered at 6023, 5988 (and slightly too small).

Question: This drift looks visually significant but maybe this is just random fluctuation of the boundary? It would be more convincing to see larger movements.

#### Run 2:

Continuation of run 1 until 12.9 trillion steps. Analysis by analyse_bitmaps.cpp at commit 7b854a4 (HEAD -> orange_instability, origin/orange_instability) Made Statistics class. Added code to find radii.

Measured centroid at 6025, 5987 - has moved 28 pixels since start.

![image](https://github.com/timhutton/turmite-trajectories/assets/647092/dda57da1-091f-44b4-8628-3dd79b661765)

Radius of blob deviates by up to 5 pixels, or 0.08%.

I'm not sure this is significant. I'd want to see consistent deviatation for a continuous range of angles. We see this slightly for 0-40 degrees but it's not very convincing - it is not far outside the noise. You might expect the initial stages of deformation to be an elongation, ie bulges that are 180 degrees separated.

Need to run for longer. Or see if deviation is consistent over long time periods? 

Jim Propp says: "It's possible that deformations of oranges are mesoscopic: growing to infinity in absolute terms but shrinking to zero in relative terms. Ditto for the drift of the disk's center."

Can we get numerical evidence for/against this? Maybe measure the eccentricity of the blob over time (some version based on max and min radii) and see if it tends to increase or decrease. Because small deviations will tend to change/disappear, it is the gross deformations that we expect to be the first evidence. Maybe show that with high noise the deformation grows, and see how that changes with the noise level.

### Effort:

Try to understand the causes of disc growth. Find something to measure that will tell us if these causes apply to the same extent at larger sizes.

Compared to a usual random walk on a grid, paths on a Truchet tiling appear as if repelled by the boundary. Thus the turmite will spend more time moving around inside the orange than growing it, compared to a random walk. But how to quantify this and decide what it tells us about instability?

Idea: Run a turmite but randomize the state of the cell it is leaving. This might lead to deformation sooner, possibly?

TODO: Add noise to the background. At some threshold (e.g. 50%) is there a point at which the turmite no longer grows a disc?