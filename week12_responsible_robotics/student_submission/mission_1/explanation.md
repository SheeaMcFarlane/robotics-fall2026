# mission_1 explanations

## necessity

The robot only needs to know that someone may need help, not who they are. Event features like posture change, no motion, or a fall signal are enough, and they reached 0.84 utility against a 0.80 threshold. I deliberately excluded continuous video, cropped person images, stored raw video, and identifiers in logs, because they expose bystanders and identities without improving the assistance decision.

## lifecycle

The robot's sensor sees a person lying motionless. It processes this locally and converts it to an event feature ("possible fall," timestamp, location zone), then discards the raw frame. Before assisting, it asks for just-in-time opt-in. The logged event has identifiers removed and is kept at most 24 hours. Only authorized roles can read it, and it is deleted automatically at 24 hours or earlier if the person requests deletion.

## tradeoff

The design passed 8/8 requirements with utility 0.84 and risk score 1, so I traded some detection accuracy for much lower privacy risk. Some people will be missed or will decline the opt-in. The checks do not cover function creep: authorized staff could later reuse event logs to track people's movements, which the access and retention settings would not prevent.
