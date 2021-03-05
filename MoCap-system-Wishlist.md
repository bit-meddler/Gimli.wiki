
## MoCap Operator's wish list
For years I've wanted to pick a single 2D Detection in a camera view and ascribe an identity to it, and have this either contribute to the solve, or discipline a 'fill'.  For years I've wanted to be able to do a system calibration after the last take, and "back apply" this to the take and get the best possible data.  For years I've wanted to be able to capture the realtime during a shoot and use this as a basis for the post-processing.  For years I've wanted to selectively re-track a single limb segment (say, after a death sequence) without re-tracking the entire performer or take.

Capture Wish list:
* Capture all assets into single capture folder, not scatter gun them across the filesystem _(looking at you Shogun)_
* Realtime ROMing
* Realtime ROM recovery - with other Objects in the scene
* Arm -> Capture -> Cut workflow
* Non-destructive Solver reset during recording
* Auto ID Props from 'aware' database
* Associate Props with performers
* Interactive "Action"/"Cut" point logging durring recording

Post Wish List:
* Realtime recorded
* Realtime re-track
* 1-Ray labelling
* Selective re-tracking of Subjects
  * Selective Labelling of markers
* Selective application of processes to characters
 * If I'm working on A & B I don't need to re-solve C, D, and E in the scene.
* Good Velocity / Cliff limits when labelling
* "Long operation complete" hint sound effect
* Posable skeleton to boot tracking
* Co-articulated joints
* limb segment inertia factored into tracking / prediction / solving
* "Export Alias" attached to subjects, so multipule (differently named) subject calibrations always produce well named files
* and many more...
