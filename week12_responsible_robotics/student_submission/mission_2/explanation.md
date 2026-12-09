# mission_2 explanations

## diagnosis

In good lighting, the robot made no mistakes. In low light and with a mobility aid, it missed 2 of 4 people who needed help. In the darker scene, it missed 2 of 4 and also had 1 false alarm. Missed people matter most, because someone who needs help gets none. A false alarm only wastes a little time. The big problem is that the robot works well for one group and badly for the others.

## intervention

I used extra calibration data, a lower threshold of 0.50, and a narrow band where uncertain cases go to human reviewers. The robot's scores were off in harder conditions, so calibration data helped it score those people more accurately. Reviewers then checked the cases that were still unclear. This assumes the new data matches real life and that reviewers are accurate and quick. A threshold alone is not enough because the scores overlap. In the darker scene, one person who needed help scored lower than one who did not, so no cutoff fixes both.

## tradeoffs

People in low light, dark scenes, or using mobility aids benefit most. Their misses dropped from 6 of 12 to 0, overall correct decisions rose from 25 of 32 to 32 of 32, and there were no false alarms. The cost is that 9 of 32 samples (28%) needed human review, so the robot decided 72% on its own. Reviewers carry that work, and people in dark scenes wait longest, since half of their cases were reviewed while none in good lighting were. What remains uncertain is whether results hold with more people, imperfect reviewers, and combined conditions like dark scenes with a mobility aid.
