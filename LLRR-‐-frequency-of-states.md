Roger Antonsen conjectured that states 0 and 2 (out of 0,1,2,3) occur with frequency 1/3.

Numerical evidence supports this: 

![apple_state_counts](https://github.com/timhutton/turmite-trajectories/assets/647092/834007e6-a811-4e80-b7c5-3fc78a8783f7)
![orange_state_counts](https://github.com/timhutton/turmite-trajectories/assets/647092/8331b120-ec4e-4b4d-b221-bf6ee45b8e2f)

Time-averaged ratios:

Orange: 0.331818101, 0.180414278, 0.334082881, 0.153684741

Apple: 0.332079534, 0.180216676, 0.335028116, 0.152675674

So it does seem that states 0 and 2 have a ratio of 0.33.. over all visited cells. And that the same ratios are seen in the apple and orange cases. And that states 1 and 3 have stable frequencies of 0.18.. and 0.15.. respectively.

One important implication of this is that hot cells (states 1 and 3, those about to flip their Truchet tile) are less common than cold cells:

  | orange | apple
-- | -- | --
hot: | 0.334011 | 0.333043
cold: | 0.665989 | 0.666957

Given that the transitions are cold -> hot -> cold -> hot this seems surprising.

Another interesting observation is that L tiles (states 0 and 1) are more common than R tiles (states 2 and 3):

  | orange | apple
-- | -- | --
L: | 0.511656 | 0.511202
R: | 0.488344 | 0.488798

![image](https://github.com/timhutton/turmite-trajectories/assets/647092/52b15820-2aac-4829-924b-e115519a2c67)

### Open Questions:

1. Why do we see this pattern of frequencies in LLRR? Why is cold more common than hot?
2. If we start on a field of state 2 (turn right, cold) do we see R as more frequent than L?
3. [From Jim] Is the 1/3, x, 1/3, 1/3 - x pattern found uniformly throughout the growing apple / orange? Or does it only show up when you look in the bulk? It would be very interesting if the “x” had different values near the origin as opposed to far away.
    - Note that 'x' here is the L/R difference.