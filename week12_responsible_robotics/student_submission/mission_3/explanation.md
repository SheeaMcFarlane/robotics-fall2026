# mission_3 explanations

## scenario_trace

In a scenario where there is a person nearby, the robot senses a person, checks that its speed is under 0.20 m/s and that it stays at least 1 m away, shows a light and plays a sound, and acts only within those limits. In a scenario where confidence is low if it isn't at least 95% sure what it sees, it stops, signals that it needs help, and waits for a human instead of guessing. And in a scenario where network is lost, if the connection drops, it keeps its safety rules running locally, stops moving, and asks for help, so it never relies on a remote system to stay safe.

## accessibility

Each feature covers what the others can't. Lights help people who can't hear. Sounds help people who can't see. Text controls help people who can't use their voice or hands easily. The physical stop button works even if the screen or sound fails. So nobody depends on just one sense. One need still missing is for people who can't reach or press a button. Voice control or a remote stop would help them.

## authority

The robot can act on its own only for low-risk moves when it is at least 95% sure, moving slowly, and staying 1 m from people. A human must confirm anything important, like touching someone or calling for help for them. Anyone nearby can stop the robot with the emergency stop or physical stop button. This keeps risky decisions with people and lets the robot move quickly for harmless tasks. The cost is that help can be slower.
