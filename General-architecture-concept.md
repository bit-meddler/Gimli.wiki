# MoCap System
The MoCap system will have a device that governs Sync of the Cameras, and a bunch of Cameras themselves.  The cameras emit various flavours of data packet, and receive C&C messages.  The Sync device will do the same, but not frequently.  Sync may be distributed to the cameras as a hi/low pulse on an wire which in turn triggers the camera strobes.

# Gimli
## Acquisition and Camera control
The "Arbiter" acts as a Communications broker, it will have a number of pluggable "communicators" that speak to the Cameras (and Sync system), and frame Assembly managers (eg. DetMan) that accept the data coming from the Cameras and does _the right thing™_.

Command and Control of the Arbiter - and thus the cameras - is done by a very simple "platonic" verb / noun language sent as plan text (bytes).  this is done on top of ZMQ req/rep and pub/sub channels.  A Client such as the [[Cam Control UI]] will make a req/rep link to the arbiter, and then subscribe to various topics, such as centroids and system state / topology changes.  Several camCtrls could be running, so several operators can setup the system or QA the centroid stream while other Clients do other things, eg realtime.

CamCtrl or the Arbiter should be able to save and load "hardware settings" files, such that once optimally tuned the system can be restored to this configuration each time it is used, without having to tweak settings in CamCtrl.

## Data Recording
Todo

## Calibration
Todo

## Subject Creation
Todo

## Post Processing
Todo

