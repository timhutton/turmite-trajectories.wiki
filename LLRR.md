# Is there a satisfying explanation for the almost-cardioid shape of LLRR?

Starting on a field of state 0, LLRR grows like this - why?

![apple_growth_shorter](https://github.com/timhutton/turmite-trajectories/assets/647092/b2c3f1ee-9da9-49c7-8fd2-e002ae9a0422)

Using these things we think we know:
- In the general case (from a noisy starting point), the LLRR turmite makes a random walk.
- When starting from everything in state 0 (and starting at the origin and pointing south, without loss of generality):
  - The turmite maintains the bilateral symmetry by mirroring its path when it crosses the x-axis. This leads it back to the origin. See the Further Travels with My Ant paper.
  - When the turmite hits the edge of its shape it turns left. (The first L in its name.)

We set up a random walk process with the following properties:
- The turmite starts at the origin O facing south.
- We draw a boundary with some shape around the origin.
- Each step is to one of the 4 neighbors at random.
- If the turmite hits the boundary we make a note of where on the boundary it hits: B. We then undo this last step.
- We forbid the turmite from entering the region to the left of the line OB. Steps that cross this line are ignored.
- The turmite may hit the boundary multiple times. We note each impact and update B each time.
- Eventually the turmite will cross the x-axis. We reset B and reset the turmite to the origin.

<!--<img width="800px" src="https://github.com/timhutton/turmite-trajectories/assets/647092/0d733dbc-48ea-4612-90ac-fb8feb8a21ab"></img>-->

<!--<img width="800px" src="https://github.com/timhutton/turmite-trajectories/assets/647092/24d5bcb8-765e-4c32-ab53-5337b651fcaa"></img>-->

<img width="800px" src="https://github.com/timhutton/turmite-trajectories/assets/647092/2bb0bf19-7c55-4b85-8279-47bcbfc70781"></img>

Illustration: Starting from the origin O (center), the turmite has made a random walk (blue path) and has impacted the boundary (white curve) at B. The area in red (to the left of the line OB from the origin to the impact point) is now forbidden and moves into it are ignored. We restart when the turmite crosses the x-axis (horizontal line through O).

Starting from a shape with left-right symmetry, as shown above, we find that the boundary has more impacts on the right. Over many runs we collect the number of impacts at each point along the boundary. We can then adjust the boundary and start from scratch. (The top half of the boundary is the same as the bottom.) If every point on the boundary gets the same number of impacts on average then no further changes are needed and we say the process has converged.

## Implementation:

See shape_test.cpp in the repo. The boundary is parameterised in polar coordinates. After each run we adjust the radii at each angle to attempt to correct the shape. It does seem to converge.

## Results:

At commit 4f682ab.

White line: result of our random walk simulation process.

![image](https://github.com/timhutton/turmite-trajectories/assets/647092/332f3d2c-1acb-4a62-a4dd-b9e8748e6685)

TODO: add animation of development from circle.

Show on top of LLRR. Black line: cardioid. White line: result of our random walk simulation process.

![image](https://github.com/timhutton/turmite-trajectories/assets/647092/03820bbd-4177-4e72-8aae-6927e15d0a1e)

It has many of the correct properties, of two indentations, with the left one being closer to the origin and more prominent.

But the shape isn't quite correct. The indentations are both too prominent.

### TODO:

- Are the details of the implementation critical, or is the random walk process as described above flawed?
- Instead of a random walk that crosses itself, perhaps try sampling in a different way:
  - Start with a short loop that returns to the origin.
  - Grow+move each section of it at random, as long as no self-intersection occurs and as long as it doesn't cross the boundary.
  - Can we then show that this process hits the boundary equally along its length (for the converged shape)?
