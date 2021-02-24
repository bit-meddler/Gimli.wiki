# Prediction
Once a Subject has booted and we have X frames worth of animation data, for each animation channel we will be able to compute multiple orders of the derivative of it's motion.  Simply we assume the Subject will keep doing what it was doing, and make a pose prediction based on this.  If we project the predicted pose back into each camera view, we should then [[propagate|Label-Project]] the projected IDs to the closes Dets.

## Occluded Markers
A problem with this strategy is that the 'body' of the Subject will occlude some markers, and [[re-projecting|Label-Project]]  all markers might lead to very bad miss-labelling.  Could some protection against this situation be made?

In an 'offline' situation it would be reasonable to draw a 3D Scene from the camera's position and then only project the visible markers, but with 70 cameras at 120fps this might not be possible on the mocap stage.

## Majority Vote
If we could combine pose prediction and [[2D Prediction|Tracking-2D]] with a third data point, we could instigate majority voting for initial frame labelling.