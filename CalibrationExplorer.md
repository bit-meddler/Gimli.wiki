# What does it do?
This will be a UI to explore various parts of the Maths needed to calibrate the mocap cameras.  It will need:
* 3D ViewPort to show the final calibrated positions of cameras, and the 3D Reconstructions of the calibration routine.
* A 'Matrix Explorer' UI to set up a camera from simulated or known data, and check the K, RT, and P matrixes this would produce.
* Tools to help visualize Solving F and E matrixes of a pair of cameras
* Tools to help visualize the Bundle Adjustment phase of camera calibration
* Related tools to set constraints, such as wand size
* Updates to the [[Qt MVC]] to enable the above
* Wand Labelling (3 or 5 Mkr)
* Alternate Calibration methods (Survey Points, LIDAR, _TBD_)
* Import or Export of Calibrations from other systems (OpenCV, MoCap Systems, 3DE, ???)