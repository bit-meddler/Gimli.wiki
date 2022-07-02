# 220702 - Wrote a 'pipeline' Concept UI
To certain MoCap users it will be **very** familiar, but I need to do something to keep moving along on Gimli.  The idea is that the Post-Processing software will have various _operations_ that one needs to perform on the data, like reconstructing 3D data, booting a labeling hypothesis based on this, tracking the labels through the scene, etc.  The operations are fairly 'rote' so to speak, and could be executed as a batch.  The pipeline UI lets the user sequence a number of operations, with configurable parameters, and then run them all or start running at a given point in the sequence.  Practically, I use the pipeline as a palette of frequently used tools pre-configured to suit the file I work on.

Going deeper into the program I need to think about operations, these also need to hook into the Qt Undo stack.

# 220629 - Damn been away too long
rpiCam stalled embarrassingly, think there is a bug in Connected Components, but the Vectorized NEON stuff is amazing.  Also stalled as there isn't a good PTP setup on the pi... yet, well as of June 24th [And this commit](https://github.com/raspberrypi/firmware/commit/cbcefbc87a72458406c924f44d2525fe76470efb) The CM4 now has a PTP enabled timestamping NIC.  It's a pain I have 4 Pi3B+ as my test-bed.  though if I could enable Soft stamping on them, and get a CM4 to act as the main sync unit, that would be good enough for developing project a bit further.  Maybe a production rpiCam would be based on the CM4 with a custom interface board?

# 210531 - Working on rpiCam
Took a break from Gimli to re-start work on the rpiCam.  Last week I implemented Connected Components using a vectorized skipping strategy, and all of a sudden I think it might work.  Implemented Hu-Moments this weekend for Centroid calculations.  Having a look now at getting the rpi Camera working again.  It looks like actually hooking into the camera and getting 60fps buffers to push through the Blob detection is going to be a lot harder than the blob detection was itself.  Don't even mention frame sync of multiple pis...

# 210516 - Modern OpenGL
Why do you make everything so difficult Modern OpenGL? Why?

Got a little spinning cube demo sort of working, got simple 3D Navigation sort of working.  Can't toggle colour based on y-height, which I thought would be easy :S

# 210307 - Chipping away at the UI
Added a few more 'Trait' Data Types and UIs.  Eventually I'll have to hook this up to a backend of some kind, and also update the UI when the data changes / you select different items.  I never realised how complex this all is.

# 210227 - Rename, housekeeping, ToDos
Under advisement from F.T. I've renamed from midget to Gimli.  I think this is still an amusing contrast against 'Giant', and has the added benefit of being a slight reference back to WETA, the foremost users of the Giant MoCap system.

Starting work on the calExplorer App, I've finally tackled uiNodes and clearing up some of the Cruft from a prior implementation of the reconfigurable attribute panel.  Starting to think about how to deal with attrs that are more than just int values that control the MoCap cameras has got me thinking about updating this Panel, and Adding to the library of Widgets, so that we can control boolean, float, vec3, or other classes of attribute.

I think I need a better 'ToDo' list for this project.  I'm doing everything I can on my own, but it's still nibbling around the edges of the bigger questions I'm blocked on till I get help.

# 210220 - 'Calibration explorer'
After kicking around the calibration algo a bit, I think I need a standalone 3D App to visualise camera calibrations, and the formation of the Projection matrix / it's decomposition into [K,RT] matrices.  The OpenGL end is probably going to be a bit beyond me as well.

# 210210 - Bit of a lul
Actually, a massive lul.  Too much going on at work and I just don't feel like programming after spending all week on it.  But I have made a push on improving documentation a bit, in the hope that I can recruit additional contributors.

# 201229 - Bit of a lul
Actually, I really need a good Timeline Widget. @TAF made a prototype, I had some ideas about overloading a slider, we never decided how the "magnification" scrollbar might work.  Well, this needs doing now because...

It's time for an "Offline" App - camCalibrate.py.  This will load a capture file (of a wand wave) and present some options: Label all, interactive label.  There will be a "Calibration" Editor that will do some stuff, the glCamViewer might need a bit of an update, and we'll need a glSceneViewer to navigate a 3D scene, and visualize the cameras as they get calibrated and refined.  This App needs to be quite "low friction" as I'll probably be requesting help from better mathematicians to get the calibration code working.

_Wild idea_ - Make Editors Nodes under the outliner?

# 201226 - Big push on MVC
Think I've got most of the loose ends of the MVC system tied up, and trying a new way of separating UI from Implementation for the attr editor - this is going to need some more work I think, as we add attrs that are not being sent to cameras over a C&C system, they need to update "model" state, and also need to save out "Hardware config" files, and load them (and publish to the Arbiter).

Got a bit of a better handle on how to conceptualize the Arbiter and the "Agents" that will attach to it (Cam Control, det receiver, transport control...)  Also thinking about zeroconf to let the Arbiter announce it's presence on the network, and agents to attach to it automagicly.  This could help do the IPC magic on Linux with ZMQ.

# 201214 - Don't feel like code grinding
It's just bringing the glCamViewer and attr editor into the MVC world, but I can't get excited by it.  Been kicking around some ideas for camera calibration.  Got too many 1/2 baked ideas hanging out in the branches, I should just merge to the mainline.

# 201211 - IT'S CHRIIIIIIIIIIIIIISTMAAAAAAAAAAAAAAAAASS
On Holiday till Jan 2021 now, and had an unexpected burst of activity this morning.  Brought more and more of the UI into MVC land, and starting to trim away the really bad hacks used to get something displaying - now it's just down to the quite bad hacks.

There is still so much to do, like a prioritized selection system with additional drawing hints.

Oh and a 3D Viewer to see if the camera calibration has worked...

Oh and er, the whole Camera Calibration as well.

# 201205 - Just type something
Feeling really low in the Motivation stakes.  Who knew it was so hard to write a fully featured 3D Application?  I really don't like the look of the current MVC/Node strategy, but in balance it's got to be better than the current Bodge that's in there at the moment...

It's just the complexity seems to be exponential, implementing MVC means updating how the attribute editor works, changing where knowledge of the camera / sync attributes live, how they work, how self configuring 'fields' in the attr edit work... we don't have a scene graph, the data is too closely coupled to the UI... how will it run headless...

# 201201 - Results of the weekend...
Nothing.  I spent days working on an RQ factorization in order to recover the K and RT Matrices from a Projection matrix.  I think it might work, but my maths isn't good enough to be confident.  Not yet ready to commit to the algo branch.

# 201127 - Long weekend
What better way to unwind after a few stressful weeks at work than by banging my head against multi-view camera calibration.
## Some todos...
* adopt Qt MVC for scene management
* Nodes
* Node Attributes UI
* Custom QListView for camera Info
* Shared QSelectionModel
* "lead" Node Highlighting
* GLCameraPanel subscribes to selection model
That should let me procrastinate enough not to touch...

## [[Camera Calibration]]
I should write a Wiki page about this, that would be good procrastination too...


# 201114 - Been thinking about this all week
## camera views not working...
Begged at work for help, got a Nope.  Thanks guys :(.  After a few evenings of banging my head on it, it was just GL_DEPTH_TEST that was inhibiting me drawing a bunch of ortho projections.  Doesn't help the bigger problem that the approach to multiple camera views is probably bad.  Meh, guess I know who not to ask for help in the future.

## first commit on the algo branch
Fuck Yher!

Bashed out a probably-not-that-good algo to label a 5-Mkr wand.  I'll see if I can get ID colouring working in the camView, then we'll see.  This could be a cool launching point for an "offline camera viewer", so we could test the timeline and load and examine files without running a simArbiter, or an Arbiter and some simCams.

## Todo
* Should revisit the sysMan.  It's growing in importance - it will need to deal with several "Genus" of hardware types - and of these, marshal "Rank"s of camera types into contagious groups so we can do normalizations of the cameras detections (scale to Hz-NDC, re-centre for wide sensors) in vectorized blocks.  Improve the C&C Protocol too please.
* OK QtMVC is pretty cool.  My brutal training at the hands of CD suggests I should use primitive datatypes, rather than objects / nodes / etc.  Though the Node approach seems to work - maybe we should go with it for now.
* `QListView` with delegates.  Good way to replace the camStatusView.  Could share Selection, etc with the model.  Also using `QWidget.update()` would selectively redraw visible items, where as currently we draw everything.
* Custom `QSelectionModel`.  To enable a "Primary Selection" or "Lead Item" model.  Similar to Maya, MotionBuilder, Blade, ...
* Modern OpenGL... uh you swine.  So the "circle" geometry shader doesn't seem to work. Not sure why.  How to colour IDs????? it's looking like an array of vec3 colours indexed by ID.  I should stop worrying about this, with 10 performers with 77 markers and some space for UI, we're talking less than 10k bytes of video memory.  But it will be a pain re-marsheling the VBO when subjects change.

# 201030 - Day off.
## After about a month of shooting, we're on a hiatus and I'm on a break.
So what better time than to gat back into OpenGL.  This is going to be somewhat important for visualizing everything to do with this project...

Just so I don't forget, pack all detections, then pack IDs into a VBO.  update attribPtrs based on s_in, s_out.  In fragment shader:  id<0 = red, id=0 = white, id>0 = blue.
