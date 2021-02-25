Wherein we discuss methods of performing a Camera Calibration.  Sadly, I don't have Andrew Zisserman on hand, so this is going to be much more of a "Layman's Guide to Computer Vision"...


# Currently known MoCap Calibration routines
## Sputnik with Dynamic refinement
The Sputnik is an item of unique appearance, and has many markers.  A possible design is a square with markers at each corner then asymmetric patterns of extra markers on each edge.  When viewed from a camera each visible marker can be Identified manually.  The positions of the markers are known, and the device is placed at the origin of the volume.  All cameras need to see the Sputnik to 'prime' their place in 3D.

Then a wand wave is conducted, this can use 1, 3, or 5 marker wand types. We can build up a good number of corresponding points with the wand wave, and refine the camera calibration from these.

## Survey and dynamic refinement
Known survey points are marked on the studio floor, and 'tapped' with the wand.  They could be sampled by a confederate at the computer pressing a key when the mark is touched, or by detecting when the wand is still for a period of time, then emitting a signal so the waver knows to move on.  The survey points have known positions in the volume, so prime the cameras.  Not all cameras will see all the points.  Seeing 6 (6 3D positions, but only 6 2D detections) will give 12 equations, so enough to solve a 4x3 Projection Matrix.

The Dynamic wave is as before.

## Dynamic wave with Origin alignment
I believe this is the most common method in commercial software.
A 3 or 5 marker wand is waved.  The arrangement of the markers is asymmetric, such that it can be reliably detected and labelled in software.

Somehow the cameras are calibrated, usually one camera will be placed arbitrarily (at the origin, looking into z for instance) it's extrinsics are locked and the other cameras calibrate with respect to its position.

Once calibrated, the origin is set by placing a known object at the position, and the cameras are adjusted into the correct positions.

The steps could be reversed perhaps, with a small number of cameras seeing the object at the origin, and taking this as a "priming" 3D position.  Then as previously discussed the dynamic calibration brings all cameras into this coordinate system.

# Calibration from Correspondences...
With a working wand labeller, we are able to make very reliable matches between views of the Wand on any frame.  So by sampling a quantity of frames, we are able to collect many pairs of correspondences for a given pair of cameras.

## The Fundamental Matrix
The Fundamental Matrix encodes the relationship between two uncalibrated cameras, given a detection in one camera it is possible to know a 'line' in the 2nd camera's viewing plane on which that detection should rest.  Computing the Fundamental matrix is our first step towards discovering the 3D positions of the cameras.

## The Essential Matrix
The Essential Matrix deals with 'calibrated' cameras - cameras for which we have an intrinsic calibration.  From this matrix it is possible to decompose two vectors, a 'baseline' vector - which is the line along which one camera sits with respect to the other, and a 'rotation' vector - which is the other camera's rotation into the scene.  However there is no length supplied for the baseline, so scale must be deduced in another way.

## The 8 Point algorithm
We are dealing with 'uncalibrated' cameras, in other words we have not primed the intrinsic matrix by conducting a 'Lens Grid' Calibration (or the extrinsic matrix by surveying the cameras with a Theodolite or LIDAR system to approximate a position and orientation).  The 8-Point algorithm forms a [system of equations](https://github.com/bit-meddler/midget/Python/Experiments/cameraCalibration.py#L251) relating corresponding detections between the two cameras.  This is solved by using SVD, and gives us the (approximate) Fundamental Matrix of the pair of cameras.  This can be refined further by enforcing the 'rank 2' nature of the Matrix.

## Estimating E from F
Solving a third time with SVD we can compute the eigen vector of the Fundamental Matrix, and plug this back in to begin approximating the Essential Matrix.  We can make a few assumptions, 1st we will lock one Camera's Extrinsic matrix, so we are attempting to solve the other camera's relative position and orientation.  We will need to make a reasonable guess of initial intrinsic matrixes for both cameras...

### Preconditioning the Data
When Detections are gathered and processed by the Arbiter, they are subject to additional scaling and centring operations.  These normalize the detections positions on an idealized sensor, with extents, -1 to +1.  When dealing with non-square sensors, the short axis receives the same pixel scaling, and is offset such that the sensors centre is (0,0).  CD says this preconditioning offers some benefits to maximising the use of a float's dynamic range, and also it is a recommended step in H&Z.  It also has some helpful side effects on the Intrinsic matrix: First a good initial guess of the optical centre will be (0,0) or some small values (1e-4); second is an interesting coincidence concerning the focal length.  While there is no guarantee this will occur in every circumstance, anecdotally every configuration of lens and MoCap camera I have used, the focal length is often very close to the sensor width.  with Cameras having 19mm wide sensors, they are often fitted with 12mm, 18mm, or 20mm lenses.  Of course there are edge cases, such as on-set mocap where an 16mm wide sensor is equipped with a 70mm photographic lens, but hopefully sufficient development on the project will have taken place to account for this, before it comes up.

## That's quite an assumption
So we begin refining the calibration with an approximate E matrix, and initial guesses of the intrinsic parameters.  We still don't have any scaling information.  Hopefully we will be able to generate P and P' Projection matrixes from the E and two estimated K and K' matrixes.

## bundle adjustment
We're now in a position where we need to reconstruct the correspondences into a Marker Cloud.  The first few iterations will probably quit erroneous.  Because we know the properties of the wand, while we are unable to give any reliable 3D positions we can assert a constraint on the distances between Wand Markers.  We know that 1->3 is 24cm, and 2->5 is 16cm for example.

# From pairs to a whole system
The idea is that we can select pairs of cameras with good coverage of corresponding 'wands', and perform a "stereo" calibration.  one camera 'Left' will be locked at the origin looking in some set direction, the other 'Right' will be transformed into a _sort of correct_ position in Left's coordinate system.  Once we have some pairs - say AB, CD, EF, GH - we pick one pair and look for the camera with most frames matching one of it's members, so for AB, we check AC, AD, AE, AF, AG, AH, BC, BD, BE, BF, BG, BH.  Once we have a 'link' - say AD - we calibrate D into A's system, update other camera in the pair into A's system, then knowing the CD relationship, transform C into A's system (knowing CD, and the change in D).  Then we do it again... find a link for ABCD and EFGH - say BH - solve, update ACD into B, and then transform EFG into B.  We should be able to grow an approximate initial configuration for the system by mopping up any other pairs into a single group.

## And then..
With the initial guess we repeat the bundle operation but for the whole system and all the detections.  We may need to do some RANSAC to filter out bad data from the sample set.  Or bring in additional correspondences by adding to the sample set.

## The Elephant in the room
We have not yet considered the non-linear radial distortion components.  I'm hoping after a few rounds of bundle adjustment we could use an external library like OpenCV to tackle this....

# Resources
A cheeky list of slides sets from various Universitys, and 3rd Party Projects attempting to solve the calibration problem.  Most seem to want to cheat by using 20+ 3D Known points to solve PnP with, and no-one is willing to boot from sparse 2D Correspondences...
+ Student work: https://github.com/sreenithy/Camera-Calibration/blob/master/Calibrartion_sree%20.ipynb
+ My Hero Michael Black's CV Course at Brown: http://cs.brown.edu/courses/cs143/2009/syllabus.htm
+ Camera Calibration with RANSAC (Brown): https://cs.brown.edu/courses/csci1430/proj5/
+ Szeliski's Book: http://szeliski.org/Book/
+ Amazing VISUAL tutorial on Linear Algebra (Basic): http://immersivemath.com/ila/ch03_dotproduct/ch03.html
+ Full course slide set: http://cmp.felk.cvut.cz/cmp/courses/TDV/2013W/lectures/tdv-2013-all.pdf
+ O'Reilly chapter on Pin-Hole Camera model: https://www.oreilly.com/library/view/programming-computer-vision/9781449341916/ch04.html



