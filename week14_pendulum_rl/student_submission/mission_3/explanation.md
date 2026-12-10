# Mission 3 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: Q-learning
- Observations: animal_distance, cart_position, cart_velocity, pole_angle, pole_angular_velocity
- Actions: -10, 0, 10
- Reward function: 1 x alive each step + -10 x fell + 0.5 x cart position + 1 x pole angular velocity
- Steps balanced: 146
- Mean cart offset: 33.9% of half-track

## Explanations

### Reward

I focused the reward on keeping the pole upright and surviving steps so the agent could reliably clear the 100-step benchmark first, which also demonstrated that simply observing the animal isn't enough to make the agent avoid it without a reward penalty.

### Observation

I included pole angle and pole angular velocity so the agent knows which way the pole is leaning and how fast it is falling, cart position and cart velocity so it doesn't drift off the track, and distance to animal so the agent has the information needed to know where the animal is relative to the cart.

### Action

I chose -10, 0, and 10 to give the agent symmetric left and right pushes to catch a falling pole, plus a neutral 0 force option so it can coast when the pole is already balanced instead of constantly overcorrecting.

### Policy_Map

The maps show what the agent learned in the few situations it visited. The preferred push shows the move it picked, like doing nothing (0) when the pole is upright and pushing (-10 or 10) when it tilts. The state value shows how safe each spot is—the yellow spot is its safe zone with high rewards, while the big blue areas are spots it never visited (since it only updated 117 out of 98,304 notebook spots).