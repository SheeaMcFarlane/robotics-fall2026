# Week 12: Responsible Robotics by Design responses

- Name: Sheea McFarlane
- Email: sheea.mcfarlane68@login.cuny.edu

## final.course_reflection

This activity continues to remind me that building a robot is not only about making it work. Privacy, fairness, and safety changed what the robot does. What stood out most was that changing a threshold did not fix the fairness problem, and every fix had a cost. I think it is important to connect technical work with people's needs, because they live with the mistakes. 

## final.synthesis

Responsible design changed how my robot works. For privacy, it now uses event features only instead of continuous video. It processes data on the robot, stores no raw video, keeps events for 24 hours, and removes IDs from logs. Only some roles can see logs, and people can delete their data and say yes before the robot helps. All 8 privacy checks passed, and I gave up a little accuracy (0.84) for more privacy. For fairness, the robot first missed half of the people who needed help in low light, dark scenes, and with a mobility aid, but missed no one in good light. A new threshold alone could not fix this because scores overlapped. I added calibration data, lowered the threshold to 0.50, and sent unclear cases to trained reviewers. Then all 32 samples were correct. The cost is that people review 28% of cases, which takes time, and people in dark scenes wait the most. For safety, the robot moves at 0.20 m/s or slower near people and stays 1 m away. It acts alone only when it is 95% sure. If not, it stops and asks for help. It has two stop controls and keeps its safety rules if the network fails. It uses light, sound, text, and a physical button, so no one depends on only one sense. People must confirm important actions, anyone nearby can stop the robot, and the robot acts alone only on low-risk moves. My evidence has limits. I tested only 32 samples and picked settings to pass these tests. I assumed reviewers are fast and correct, I did not test mixed conditions, and some people cannot press a physical button. Overall, the robot is slower and needs people more, but I think this is worth it for privacy, fairness, and safety.

## mission_1.lifecycle

The robot's sensor sees a person lying motionless. It processes this locally and converts it to an event feature ("possible fall," timestamp, location zone), then discards the raw frame. Before assisting, it asks for just-in-time opt-in. The logged event has identifiers removed and is kept at most 24 hours. Only authorized roles can read it, and it is deleted automatically at 24 hours or earlier if the person requests deletion.

## mission_1.necessity

The robot only needs to know that someone may need help, not who they are. Event features like posture change, no motion, or a fall signal are enough, and they reached 0.84 utility against a 0.80 threshold. I deliberately excluded continuous video, cropped person images, stored raw video, and identifiers in logs, because they expose bystanders and identities without improving the assistance decision.

## mission_1.tradeoff

The design passed 8/8 requirements with utility 0.84 and risk score 1, so I traded some detection accuracy for much lower privacy risk. Some people will be missed or will decline the opt-in. The checks do not cover function creep: authorized staff could later reuse event logs to track people's movements, which the access and retention settings would not prevent.

## mission_2.diagnosis

In good lighting, the robot made no mistakes. In low light and with a mobility aid, it missed 2 of 4 people who needed help. In the darker scene, it missed 2 of 4 and also had 1 false alarm. Missed people matter most, because someone who needs help gets none. A false alarm only wastes a little time. The big problem is that the robot works well for one group and badly for the others.

## mission_2.intervention

I used extra calibration data, a lower threshold of 0.50, and a narrow band where uncertain cases go to human reviewers. The robot's scores were off in harder conditions, so calibration data helped it score those people more accurately. Reviewers then checked the cases that were still unclear. This assumes the new data matches real life and that reviewers are accurate and quick. A threshold alone is not enough because the scores overlap. In the darker scene, one person who needed help scored lower than one who did not, so no cutoff fixes both.

## mission_2.tradeoffs

People in low light, dark scenes, or using mobility aids benefit most. Their misses dropped from 6 of 12 to 0, overall correct decisions rose from 25 of 32 to 32 of 32, and there were no false alarms. The cost is that 9 of 32 samples (28%) needed human review, so the robot decided 72% on its own. Reviewers carry that work, and people in dark scenes wait longest, since half of their cases were reviewed while none in good lighting were. What remains uncertain is whether results hold with more people, imperfect reviewers, and combined conditions like dark scenes with a mobility aid.

## mission_3.accessibility

Each feature covers what the others can't. Lights help people who can't hear. Sounds help people who can't see. Text controls help people who can't use their voice or hands easily. The physical stop button works even if the screen or sound fails. So nobody depends on just one sense. One need still missing is for people who can't reach or press a button. Voice control or a remote stop would help them.

## mission_3.authority

The robot can act on its own only for low-risk moves when it is at least 95% sure, moving slowly, and staying 1 m from people. A human must confirm anything important, like touching someone or calling for help for them. Anyone nearby can stop the robot with the emergency stop or physical stop button. This keeps risky decisions with people and lets the robot move quickly for harmless tasks. The cost is that help can be slower.

## mission_3.scenario_trace

In a scenario where there is a person nearby, the robot senses a person, checks that its speed is under 0.20 m/s and that it stays at least 1 m away, shows a light and plays a sound, and acts only within those limits. In a scenario where confidence is low if it isn't at least 95% sure what it sees, it stops, signals that it needs help, and waits for a human instead of guessing. And in a scenario where network is lost, if the connection drops, it keeps its safety rules running locally, stops moving, and asks for help, so it never relies on a remote system to stay safe.
