# Mission 2 submission

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)
- Algorithm: DQN
- Observations: cart_position, pole_angle, pole_angular_velocity
- Actions: -10, 0, 10
- Reward function: 1 x alive each step + -10 x fell + 0.5 x cart position + 1 x pole angular velocity
- Steps balanced: 114
- Mean cart offset: 7.1% of half-track

## Explanations

### Reward

I gave +1 for each step the pole stays up and -10 for falling. I also added a term for the cart's distance from the center, so the agent stays near the middle of the track.

### Observation

I used cart position, pole angle, and pole angular velocity. The pole values show how it leans and falls. The cart position lets the agent stay near the center, which this mission needs.

### Action

I used -10, 0, and +10, which means push left, no push, or push right. Left and right balance the pole, and no push lets the agent make gentler moves and settle near the center.

### Policy_Map

The preferred-force map shows the best push for each situation. It is red when the pole is rotating right, so the agent pushes right, and blue when it is rotating left, so it pushes left. The value map is highest when the pole is near upright and slow. So the agent learned to push toward the lean to catch the pole.