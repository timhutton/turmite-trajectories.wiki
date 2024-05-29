Take an infinite Truchet tiling all in the same state. Randomly flip tiles inside a disc of radius R. Pick a point inside the disc. It lies on a loop. What is the expected path length? Does it scale with the size of the disc?

Some example paths:

<img height="370" src="https://github.com/timhutton/turmite-trajectories/assets/647092/dc52a478-9928-4d04-8817-8946e1bebe81" />

## Method:

For a disc of radius R with measured area on the grid A, we find the loop length relative to A. Then for different disc sizes we take 10k samples and make a histogram.

See path_lengths.cpp at commit 73bbd7d (HEAD -> starting_disc, origin/starting_disc) Output histogram instead of raw values.

## Results:

loop length per unit area | R=50 | R=100 | R=200 | R=400 | R=800
--|--|--|--|--|--
0.0...0.1|7340|7859|8264|8612|8884
0.1...0.2|424|391|337|302|332
0.2...0.3|322|316|295|340|346
0.3...0.4|320|313|341|358|343
0.4...0.5|331|372|368|294|95
0.5...0.6|348|332|269|91|0
0.6...0.7|354|265|117|3|0
0.7...0.8|313|128|9|0|0
0.8...0.9|179|24|0|0|0
0.9...1.0|64|0|0|0|0

We can see that the loops get proportionally smaller relative to the area of the disc.

As a graph:

![image](https://github.com/timhutton/turmite-trajectories/assets/647092/2bf9f91b-ba01-42d8-890a-800561e6e6c2)

## Discussion

If this sort of path length analysis applies to LLRR when growing an orange then I think it implies that as the orange becomes large it will become unstable and deform, as the turmite will hit the boundary more often than it travels around the whole disc.

TODO: repeat analysis for expected proportion of L and R cells seen in LLRR. (See [LLRR - frequency of states](https://github.com/timhutton/turmite-trajectories/wiki/LLRR-%E2%80%90-frequency-of-states).)

## Prior work

On an infinite randomized grid, Pickover [1] found that "the fraction of closed circles is approximately 0.054 and the fraction of dumbbell shapes is approximately 0.0125" (reported in [2]).

## References

[1] Pickover, C. A. "Picturing Randomness with Truchet Tiles." J. Recr. Math. 21, 256-259, 1989. (I can't find a copy.)

[2] https://mathworld.wolfram.com/TruchetTiling.html