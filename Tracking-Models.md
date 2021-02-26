# Definition of terms and language...

## Other Systems

### Vicon
The current Vicon method tracks a low complexity 'Labelling' Skeleton, and performs a higher resolution solve using a 'Solving' Skeleton.  Both Skeletons are created from 'Skeleton Templates'.

### Optitrack
A Built-In template is used, so operators are unable to customize it, or create skeletons for animals, props, etc.  How the skeleton and interrelation of markers is represented is unknown. Judging from the errors and fails I've seen it is a 'Rigidbody' solver (like the old MoBu Actor).

### Giant
It's a maze of files.   PSP, PDF, BDF, SDF, LMT, PPF.  The 'Template' is a PSP pointing to PDF, BDF, SDF, and LMT.  PDF, BDF, LMT Define the skeleton and attachment of Markers, SDF is how to fit it to a specific actor.  During Scaling and Actor specific BDF is minted (but the PDF and LMT define the solve, so are constant) and a PPF is computed.

### MAC
Similar to Vicon, a skeleton is constructed and has markers attached.  Confusingly, when the subject it calibrated the 'scaled' skeleton and updated marker positions are known as a template!  Separate 'Templates' are available for humans and props.  In construction of the Template or Markerset there are some advanced options for creating Virtual Markers.  Unlike Vicon or Giant, the operator may define the markers used to ID the performer (linkages), and also visualize these quite nicely.

### Qualisys
Be interesting to know their approach, I don't see any reference to custom Markersets in the documentation online...



