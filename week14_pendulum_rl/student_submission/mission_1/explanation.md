# Mission 1 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: Q-learning
- Observations: pole_angle, pole_angular_velocity, cart_position, cart_velocity
- Actions: -10, 10
- Reward function: 1 x alive each step + -10 x fell + 1 x pole angle + 1 x cart position
- Steps balanced: 133
- Mean cart offset: 4.5% of half-track

## Explanations

### Reward

I gave +1 for each step the pole stays up and -10 for falling. This makes the agent want to keep balancing and avoid dropping the pole.

### Observation

I used pole angle, pole angular velocity, cart position, and cart velocity. The pole values show which way it leans and how fast it falls. The cart values show where the cart is and how fast it moves.

### Action

I used -10 and +10, which means push left or push right. Two choices keep the table small, and they are enough to balance the pole.

### Policy_Map

The preferred-force map shows the best push for each situation, like the best arrow in the grid game. Blue means push left and red means push right. The agent pushes toward the lean to get under the pole. The value map is highest when the pole is near upright and lowest when it is falling fast. The agent balanced for 133 steps but updated only 105 of 8,192 table values, so it has only learned part of the possible situations.