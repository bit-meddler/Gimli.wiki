# Prediction
Once a Subject has booted and we have X frames worth of animation data, for each animation channel we will be able to compute multiple orders of the derivative of it's motion.  Simply we assume the Subject will keep doing what it was doing, and make a pose prediction based on this.  If we project the predicted pose back into each camera view, we should then [[propagate|Label-Project]] the projected IDs to the closest Dets.

## Occluded Markers
A problem with this strategy is that the 'body' of the Subject will occlude some markers, and [[re-projecting|Label-Project]]  all markers might lead to very bad miss-labelling.  Could some protection against this situation be made?

In an 'offline' situation it would be reasonable to draw a 3D Scene from the camera's position and then only project the visible markers, but with 70 cameras at 120fps this might not be possible on the mocap stage.  Thinking about this, it's only an occlusion test so rather than full mesh rendering it could be simplified with AOBBs on each articulated segment, then an intersection test for each... still kind of heavy.  With simple rendering and modern GPUs maybe I'm worrying about nothing.

## Majority Vote
If we could combine pose prediction and [[2D Prediction|Tracking-2D]] with a third data point, we could instigate majority voting for initial frame labelling.

I've got it!  Round one, compare 2D predictions with pose-predicted 3D projections.  If they agree, accept.  If they disagree, ignore.  Both 2D and 3D assigners should be able to return a 0 for "IDK!" situations.  Solve for N iterations using assignments we have, then Project again, with interest in only previously unassigned labels.  We now have 3 votes for ambiguous labellings.  For new detections (not assigned by 2D predictions), these should also be applied.  Solve again.