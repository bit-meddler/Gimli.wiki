# 2D Tracks - MoCap
In the case of MoCap Cameras, the Detections have no 'evidence' to uniquely ID themselves, what we know is the configuration of the last frames: per camera, some of the Dets have an ID; if we have several prior frames, with the same ID present we could make a 'motion prediction' based on 1st and 2nd derivatives of it's motion vector.

Alternatively we could propagate the ID of the prior Det to the closest new Det.

# 2D Tracks - Matchmove
If we were pacing trackers in a video file, these would have the appearance information of the target to compare, and typically with this being an offline system, we could use more complex tracking stratagems, such as have a 'search box' and manual intervention support.  we could maintain a [[EKF|Karlman-Filter]] per tracker, for example.