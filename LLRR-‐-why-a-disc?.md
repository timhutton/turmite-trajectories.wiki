Work in progress! Not a proof! Not even a coherent argument at this point.

# Is there a satisfying explanation for why LLRR makes a disc when the starting field has some random states?

LLRR on a field of all state 0 gives the almost-cardioid, the 'apple'. If we tweak some of the states it makes a disc instead, the 'orange'. Why? Why doesn't the disc elongate or deform over time?

Greg Turk asks (August 2026): "Another mystery about the disc shaped growth is why there is no obvious directional bias due to the underlying grid.  It takes fewer steps to get to the border when traveling directly along the horizontal or vertical direction.  It takes more steps to get to the border along a diagonal.  So why doesn’t it grow into a rounded diamond shape?"

### Experiment 0:

By looking at the trails (the last 10k steps of each million steps) we notice that the turmite seems to return to the origin far more than we might expect for a random path:

![orange_growth_with_paths_smaller2](https://github.com/timhutton/turmite-trajectories/assets/647092/ea47ca77-6a03-4dbc-87c6-d5973754d57e)

How does the turmite navigate back to the origin so frequently?

Note: Below experiments seem to contradict this finding. Maybe it is just a visual illusion.

### Experiment 1:

If we initialize the turmite off-center inside a disc of random states (uniform over 0,1,2,3), we notice that the disc grows from the disc center (big white dot), not the turmite starting point (small white dot):

![off_center_disc_growth2](https://github.com/timhutton/turmite-trajectories/assets/647092/c3257d02-a1de-4b75-a3ff-9fae97b81907)

This simple result actually tells us lots about why it makes a disc. It tells us that it is not some pattern of states that allows the turmite to return to the origin every time (as I originally conjectured). It tells us that the pattern of states in the disc isn't relevant at all (since here it is randomized) and the circular growth must be the result of the statistical nature of the random walk the turmite makes.

TODO: use expected probabilities of each state in the disc. (And also try with different distributions.)

TODO: verify that this finding holds for many runs and state probabilities.

### Experiment 2:

Let's look at the Truchet tiling (from the Further Travels with my Ant paper) for a disc of random states in a field of state 0. The path ahead of the off-center turmite (discounting changes it will make) is shown.

![random_truchet_disc_paths](https://github.com/timhutton/turmite-trajectories/assets/647092/dc52a478-9928-4d04-8817-8946e1bebe81)

On a larger disc:

![random_truchet_disc_paths_larger](https://github.com/timhutton/turmite-trajectories/assets/647092/cebdb880-9b93-41bb-9529-afa92820ec3f)

From this very limited sample we notice that quite often the paths are very long and reach across the disc. By the time the disc has grown by one cell all around the centroid of the path taken will be very close to the center of the disc, unlike for the same number of steps with a random walk. [Can we measure this? Prove this?]

As the turmite flips the Truchet tiles it will change the path. But flips are somewhat infrequent? Hot cells (states 1 and 3) are only a third of all the cells in the visited area. (See [LLRR - frequency of states](https://github.com/timhutton/turmite-trajectories/wiki/LLRR-%E2%80%90-frequency-of-states).)

My previous mental model of a random walk was: take steps N/S/E/W at random. After many steps the centroid of the walk would be at the starting position, on average. For a turmite near the edge of a disc this would cause more growth on that side, which is not what we see!

Instead a path on a Truchet tiling in a random disc surrounded by state 0 is more like: pack a long piece of string into a small container. The turmite will travel around inside the disc a lot before returning to the starting position. The centroid of those walks will be biased towards the center of the disc, and only weakly to the starting position.

This model makes a prediction: For a growing blob of any shape surrounded by state 0 the eventual disc will be centered on the centroid of the original blob, irrespective of the initial position of the turmite. (Maybe not *any* shape but shapes without bottlenecks.)

### Experiment 3:

For a disc of random states in a field of state 0, all the paths are loops. How does the expected path length vary with disc size? If it is proportional to the area of the disc then this might be supporting evidence for the above reasoning. If very large discs have shorter paths then we would instead expect large discs to become unstable over time and deform.

See: [Truchet disc path lengths](https://github.com/timhutton/turmite-trajectories/wiki/Truchet-disc-path-lengths)

## Prior work:

Some study of path lengths in Truchet tiling:
- Pickover, C. A. "Picturing Randomness with Truchet Tiles." J. Recr. Math. 21, 256-259, 1989. (I can't find a copy.)
- W. Patrick Hooper "Truchet Tilings and Renormalization" https://arxiv.org/abs/1103.6046

Commit: 4342ece (HEAD -> starting_disc, origin/starting_disc) Larger world