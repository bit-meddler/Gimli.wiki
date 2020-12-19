Wherein we discuss methods of performing a Camera Calibration.  Sadly, I don't have Andrew Zisserman on hand, so this is going to be much more of a "Layman's Guide to Computer Vision"...


# Currently known MoCap Calibration routines
## Sputnik with Dynamic refinement
The Sputnik is an item of unique appearance, and has many markers.  A possible design is a square with markers at each corner then asymmetric patterns of extra markers on each edge.  When viewed from a camera each visible marker can be Identified manually.  The positions of the markers are known, and the device is placed at the origin of the volume.  All cameras need to see the Sputnik to 'prime' their place in 3D.

Then a wand wave is conducted, this can use 1, 3, or 5 marker wand types. We can build up a good number of corresponding points with the wand wave, and refine the camera calibration from these.

## Survey and dynamic refinement
Known survey points are marked on the studio floor, and 'tapped' with the wand.  They could be sampled by a confederate at the computer pressing a key when the mark is touched, or by detecting when the wand is still for a period of time, then emitting a signal so the waver k owe to move on.  The survey points have know position in the volume, so prime the cameras.  Not all cameras will see all the points.  Seeing 4 (4x3D positions) will give 12 equations, so enough to solve a 4x3 Projection Matrix.

The Dynamic wave is as before.

## Dynamic wave with Origin alignment
I believe this is the most common method in commercial software.
A 3 or 5 marker wand is waved.  The arrangement of the markers is asymmetric, such that it can be reliably detected and labeled in software.

Somehow the cameras are calibrated, usually one camera will be placed arbitrarily (at the origin, looking into z for instance) it's extrinsics are locked and the other cameras calibrate with respect to its position.

Once calibrated, the origin is set by placing a known object at the position, and the cameras are adjusted into the correct positions.

The steps could be reversed perhaps, with a small number of cameras seeing the object at the origin, and taking this as a "priming" 3D position.  Then as previously discussed the dynamic calibration brings all cameras into this coordinate system.

## Current work on Calibration
I accept I'm not a good mathematician, but I can still make some work on getting good data and some kind of algorithm to execute the calibration.  Big burst of work on this and here's the commit comment:

I'm  quite pleased with that, the idea is that we can get pairs of cameras, and perform a "stereo" calibration (which seems to be a well know procedure).  one camera 'Left' will be locked at the origin looking in some bogus direction, the other 'Right' will be transformed into a _sort of correct_ position in Left's coordinate system.  Once we have some pairs - say AB, CD, EF, GH - we pick one and look for the camera with most frames matching one of it's members, so for AB, we check AC, AD, AE, AF, AG, AH, BC, BD, BE, BF, BG, BH.  Once with have 'link' - say AD - we calibrate D into A's system, update other camera in the pair into A's system, then knowing the CD relationship, transform C into A's system (knowing CD, and the change in D).  Then we do it again... find a link for ABCD and EFGH - say BH - solve, update ACD into B, and then transform EFG into B.

# Resources
A cheeky list of slides sets from various Universitys, and 3rd Party Projects attempting to solve the calibration problem.  Most seem to want to cheat by using 20+ 3D Known points to solve PnP with, and no-one is willing to boot from sparse 2D Correspondences...
+ Student work: https://github.com/sreenithy/Camera-Calibration/blob/master/Calibrartion_sree%20.ipynb
+ My Hero Michael Black's CV Course at Brown: http://cs.brown.edu/courses/cs143/2009/syllabus.htm
+ Camera Calibration with RANSAC (Brown): https://cs.brown.edu/courses/csci1430/proj5/
+ Szeliski's Book: http://szeliski.org/Book/
+ Amazing VISUAL tutorial on Linear Algebra (Basic): http://immersivemath.com/ila/ch03_dotproduct/ch03.html
+ Full course slide set: http://cmp.felk.cvut.cz/cmp/courses/TDV/2013W/lectures/tdv-2013-all.pdf
+ O'Reilly chapter on Pin-Hole Camera model: https://www.oreilly.com/library/view/programming-computer-vision/9781449341916/ch04.html



