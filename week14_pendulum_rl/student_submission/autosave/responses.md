# Autosaved RL pendulum responses

- Name: (not provided)
- Student ID/email: (not provided)
- Section: (not provided)

## Reflective check-ins

### action_demo_takeaway

Coasting or stopping without pushing is impossible if the action menu does not include 0.

### background_design_parts

In this lab, one observation is the pole's tilt angle, one action is pushing the base left or right, and one reward is +1 point for staying upright. Instead of neat grid squares, the agent deals with smooth, changing numbers and has to constantly fight gravity to keep the pole balanced.

### ethical_observation_vs_reward

No, it won't avoid the animal on its own. The agent can see the animal, but seeing is not caring. It only learns to avoid contact if the reward makes contact costly, so the designer has to put that value into the reward.

### evaluation_replay_curve_DQN_300

### evaluation_replay_curve_DQN_370

The replay matched the learning curve. The curve went up with training, and the replay balanced the pole for 114 steps, above the 100 needed. The shaped reward was 98.3, so the agent was mostly doing what the reward asked.

### evaluation_replay_curve_Q-learning_120

### evaluation_replay_curve_Q-learning_360

The replay matched the learning curve. The graph rose from around 20 to stay between 100 and 160 after episode 100, and the replay balanced for 135 steps—matching the 143.4 average score and showing the agent learned to balance.

### evaluation_replay_curve_Q-learning_500

### observation_demo_takeaway

No, my best run did not need all four observations—removing pole angle while keeping pole angular velocity still allowed the agent to balance well.

### pendulum_state_variables

Pole angle tells you the lean, and pole angular velocity tells you whether it is still rotating.

### policy_map_reading_DQN_300

### policy_map_reading_DQN_370

In the red region, the pole is rotating right, so the agent prefers a push of +10 to move the cart under the pole. In the blue region, the pole is rotating left, so it pushes left. (Check this against your map, and describe what you actually see.)

### policy_map_reading_Q-learning_120

### policy_map_reading_Q-learning_360

In the bright yellow region on the bottom-right (pole leaning right between 0° and 12°, angular velocity between -1 and 1), the value is highest (over 40), and the agent chooses red (+10 force) to push right and catch the pole.

### policy_map_reading_Q-learning_500

### reward_abs_angle

### reward_demo_objective

## Mission explanations

### mission_1

**Reward:** I gave +1 for each step the pole stays up and -10 for falling. This makes the agent want to keep balancing and avoid dropping the pole.

**Observation:** I used pole angle, pole angular velocity, cart position, and cart velocity. The pole values show which way it leans and how fast it falls. The cart values show where the cart is and how fast it moves.

**Action:** I used -10 and +10, which means push left or push right. Two choices keep the table small, and they are enough to balance the pole.

**Policy Map:** The preferred-force map shows the best push for each situation, like the best arrow in the grid game. Blue means push left and red means push right. The agent pushes toward the lean to get under the pole. The value map is highest when the pole is near upright and lowest when it is falling fast. The agent balanced for 133 steps but updated only 105 of 8,192 table values, so it has only learned part of the possible situations.

### mission_2

**Reward:** I gave +1 for each step the pole stays up and -10 for falling. I also added a term for the cart's distance from the center, so the agent stays near the middle of the track.

**Observation:** I used cart position, pole angle, and pole angular velocity. The pole values show how it leans and falls. The cart position lets the agent stay near the center, which this mission needs.

**Action:** I used -10, 0, and +10, which means push left, no push, or push right. Left and right balance the pole, and no push lets the agent make gentler moves and settle near the center.

**Policy Map:** The preferred-force map shows the best push for each situation. It is red when the pole is rotating right, so the agent pushes right, and blue when it is rotating left, so it pushes left. The value map is highest when the pole is near upright and slow. So the agent learned to push toward the lean to catch the pole.

### mission_3

**Reward:** I focused the reward on keeping the pole upright and surviving steps so the agent could reliably clear the 100-step benchmark first, which also demonstrated that simply observing the animal isn't enough to make the agent avoid it without a reward penalty.

**Observation:** I included pole angle and pole angular velocity so the agent knows which way the pole is leaning and how fast it is falling, cart position and cart velocity so it doesn't drift off the track, and distance to animal so the agent has the information needed to know where the animal is relative to the cart.

**Action:** I chose -10, 0, and 10 to give the agent symmetric left and right pushes to catch a falling pole, plus a neutral 0 force option so it can coast when the pole is already balanced instead of constantly overcorrecting.

**Policy Map:** The maps show what the agent learned in the few situations it visited. The preferred push shows the move it picked, like doing nothing (0) when the pole is upright and pushing (-10 or 10) when it tilts. The state value shows how safe each spot is—the yellow spot is its safe zone with high rewards, while the big blue areas are spots it never visited (since it only updated 117 out of 98,304 notebook spots).

## Final reflection

What stood out to me most was the lesson that "seeing is not valuing." Just giving the agent information about where the animal was on the track did not make it avoid harm, it only cared when the reward function penalized getting too close. That really highlighted the value of connecting computing work with ethical considerations. In the real world, machines and algorithms do not automatically share human values. Engineers have to deliberately build safety and ethics into the goals and rewards we design, or else the system will focus only on its main task and ignore the harm it might cause along the way.
