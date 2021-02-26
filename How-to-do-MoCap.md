Ok, assuming we've got some cameras, syncronized, streaming some detections to our system...

We'll need to [[Calibrate|Camera-Calibration]] the cameras using one of the established methods.

With calibrated cameras, we can [[Reconstruct|Reconstruction]] some 3D points.

We need to define a "_[[Tracking model|Tracking-Models]]_" for whatever _'Thing'_ we will be tracking:
+ Organic (Human, Dog, Horse, Human with Arm extensions, Pupett)
+ Rigid (Melee Weapons, Boxes, Sputniks)
+ Rigid-Articulated (Doors, Clapper-board, Davits, the 'Big Bess' Tank)

We need a [[tool|Subject-Creation]] for making _Template_ Tracking Models.

We need to [[fit|Subject-Calibration]] a Template to a Subject.

We need to uniquely [[Identify|Subject-Matching]] the Subject in a scene.

We need to boot the Subject pose from the ID.

We need to [[track|Tracking-2D]] labelled detections or [[predict|Pose-Predict]] a Subject's pose from the previous frames, and re-acquire [[labelling|Label-Project]] when detections go in and out of view.

Some post tools would be nice.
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
