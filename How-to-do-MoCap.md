Ok, assuming we've got some cameras, syncronized, streaming some detections to our system...

We'll need to [[Calibrate|Camera-Calibration]] the cameras using one of the established methods.

With calibrated cameras, we can [[Reconstruct|Reconstruction]] some 3D points.

We need to define a "_[[Tracking model|Tracking-Models]]_" for whatever _'Thing'_ we will be tracking:
+ Organic (Human, Dog, Horse, Human with Arm extensions, Pupett)
+ Rigid (Melee Weapons, Boxes, Sputniks)
+ Rigid-Articulated (Doors, Clapper-board, Davits, the 'Big Bess' Tank)

We need a [[tool|Subject-Creation]] for making _Template_ Tracking Models.

We need to [[fit|Subject-Calibration]] a Template to a Subject.

We need to uniquely [[Identify|Subject-Matching]] the _Tracking Model_ in a scene.

We need to boot the [[Subject pose|IK-Solver]] from the ID'd Points.

We need to [[track|Tracking-2D]] labelled detections or [[predict|Pose-Predict]] a Subject's pose from the previous frame(s), and re-acquire [[labelling|Label-Project]] when detections go in and out of view.  Then [[Solve|IK-Solver]] the pose from the 2D labelled detections.

We need to record the 2D Detections, the 2D Labels, and the Subject's Animation channels for later refinement and export.

Then some post tools would be nice.
 * load a take
 * load a calibration
 * load subjects
 * boot subjects
 * track subjects
 * delete bad tracks / IDs
 * Soft Masking
 * re-track regions
 * refine calibration based on tracked scene
 * refine subject animation for export
 * easily switch subjects / update models
 * create "false" markers to fix gaps / bad data
 * export to Known format

At this point we have an animating skeleton, tracked hopefully in realtime, that could be exported or live-streamed into MotionBuilder for realtime display and feedback.

We could optionally tackle the challenge of Re-Targeting in this system.