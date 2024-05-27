# Is there a satisfying explanation for why LLRR makes a disc when the starting field has some random states?

LLRR on a field of all state 0 gives the almost-cardioid, the 'apple'. If we tweak some of the states it makes a disc instead, the 'orange'. Why? Why doesn't the disc elongate or deform over time?

<!--
By looking at the trails (the last 10k steps of each million steps) we notice that the turmite seems to return to the origin far more than we might expect for a random path:

![orange_growth_with_paths_smaller2](https://github.com/timhutton/turmite-trajectories/assets/647092/ea47ca77-6a03-4dbc-87c6-d5973754d57e)

How does the turmite navigate back to the origin so frequently?
-->

Experiment 1: If we initialize the turmite off-center inside a disc of random states (uniform over 0,1,2,3), we notice that the disc grows from the disc center (big white dot), not the turmite starting point (small white dot):

![off_center_disc_growth2](https://github.com/timhutton/turmite-trajectories/assets/647092/c3257d02-a1de-4b75-a3ff-9fae97b81907)

Experiment 2: Let's look at the Truchet tiling (from the Further Travels with my Ant paper) for a disc of random states in a field of state 0. The path ahead of the off-center turmite (discounting changes it will make) is shown.

![random_truchet_disc_paths](https://github.com/timhutton/turmite-trajectories/assets/647092/dc52a478-9928-4d04-8817-8946e1bebe81)

On a larger disc:

![random_truchet_disc_paths_larger](https://github.com/timhutton/turmite-trajectories/assets/647092/cebdb880-9b93-41bb-9529-afa92820ec3f)

From this very limited sample we notice that quite often the paths are very long and reach across the disc. By the time the disc has grown by one cell all around the centroid of the path taken will be very close to the center of the disc, unlike for the same number of steps with a random walk. [Can we measure this? Prove this?]

As the turmite flips the Truchet tiles it will change the path but not those statistical properties. Thus a disc will tend to grow from its center, not the turmite's position?

Work in progress! Not a proof!

Commit: 4342ece (HEAD -> starting_disc, origin/starting_disc) Larger world