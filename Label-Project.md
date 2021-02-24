Probably a core of a lot of development will be Fudging labelling by using existing labelled material (from a C3D for example) and re-projecting it into cameras to fake 2D Detections, or Label 2D Files we have - such as when figuring out how to boot labelling, etc.

We will form the Projection Matrix of every camera as part of the [[Camera-Calibration]] procedure, so simply we project the 3D Points into each camera.  in the 'Fake 2Ds' case, this is job done, in the case of 'Label 2D' this is a little harder.  We'll need to find the 2D that is closest to the fall of a reprojection and assign it the reprojection's ID.  Because Dets and IDs are in lockstep in arrays, we don't easily have direct access to them in a "2D" world.

# Approaches
## Brute Force
Project the 3Ds then work through 2Ds in order, searching for close Projections.  The projections would need to have their ID stored close at hand.

## Binning
Divide the screen into bins, then it's a much smaller brute force search of a bin or it's neighbours for close matches.