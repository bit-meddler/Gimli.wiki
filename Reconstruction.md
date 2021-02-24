# Reconstruction
_or Triangulation_

This is the process of using the calibrated system of cameras, and computing 3D Data (in the volume), based on the 2D detections seen by the cameras.  The detections are views of _real_ 3D Points  - the MoCap Markers.  We assume a good calibration has been achieved, and we have 2 or more detections for each Point (Marker) we're attempting to reconstruct.  In reality there may be Points only viewed by a **single camera**, or there may be _'spurious detections'_ in the scene, such as water bottles, the Director's Jogging pants, or the MoCap Operator's overly shiny belt buckle.

One helpful way to imagine the problem, is to think of a line - a _Ray_ - emanating from the camera's Principle Point and passing through the detection (Some acrobatics needed in reality for this analogy).  The Ray extends to infinity, and when when 2 rays cross _Intersect_ then there is probably a Point at this position.  When a number of rays intersect there is a stronger suggestion that a Point is at this position.  Due to spurious detections, there is always the chance that false reconstructions _Ghost Markers_ might be created when a 'true' ray intersects a 'false' one.

When computing reconstructions from rays like this it is extremely unlikely that the rays will intersect perfectly, so there should be some slack value in the system to allow this.  A more advanced concept would be to think of the rays as cones, such that there further from a camera they are, the more implicit slack they are allowed.  Once a group of rays have been found to intersect, the 3D reconstruction can be computed - again as a guard against imperfect calibration or noise in the system, the 3D position is usually solved as a point closest to all the rays. (The centre of a ball that touches them all).

# Relating to Stereo vision
When dealing with 2 cameras, given we have computed the Fundamental or Essential matrix and are beginning to form Projection matrices, we will be _Triangulating_ the reconstruction.  This is specifically a 2 camera situation.  There is a line - the _Baseline_ - between the Principle Point of the 2 cameras, and this forms the base of a triangle with the Point at it's Apex.

## The Tilt
If it is not known that the detections in 2 cameras are of the same Point, we can use the epipolar constraint to give a 'band' where a Detection in one view might have a counterpart in the other.