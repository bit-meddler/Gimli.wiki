# Definition of terms and language...

## Other Systems

### Vicon
The current Vicon method tracks a low complexity 'Labelling' Skeleton, and performs a higher resolution solve using a 'Solving' Skeleton.  Both Skeletons are created from 'Skeleton Templates'.  You may create a template from scratch, or by altering an existing template.  Build a Skeleton hierarchy, and attach markers to Joints - creating a 'constraint' component and a useful visualization of this link between marker position and Joint.  The Skeleton needs to be 'paramitized' such that the Joint 'lengths' can be scaled to suit the Bodyplan of the performer.  Modern (Blade3+) versions allow some complex parametrization that is solved during the Subject calibration.  More modern versions of Shogun may be losing the ability to create complex skeletons as Vicon increasingly drink the Deep Learning Kool-Aid.  The ROM Fits the Templates to the Performer.

### Optitrack
A Built-In template is used, so operators are unable to customize it, or create skeletons for animals, props, etc.  How the skeleton and interrelation of markers is represented is unknown. Judging from the errors and fails I've seen, it is a 'Rigid body' solver (like the old MoBu Actor).

### Giant
It's a maze of files.   PSP, PDF, BDF, SDF, LMT, PPF.  The 'Template' is a PSP pointing to PDF, BDF, SDF, and LMT.  PDF, BDF, LMT Define the skeleton and attachment of Markers, SDF is how to fit it to a specific actor.  During 'Scaling' (Fitting) an Actor specific BDF is minted (but the PDF and LMT define the solve, so are constant) and a PPF is computed to ID the subject.

### MAC
Similar to Vicon, a skeleton is constructed and has markers attached.  Confusingly, when the subject is calibrated the 'fitted' skeleton and updated marker positions are known as a template!  Separate 'Templates' are available for humans and props.  In construction of the Template or Markerset there are some advanced options for creating Virtual Markers.  Unlike Vicon or Giant, the operator may define the markers used to ID the performer (linkages), and also visualize these quite nicely.

### Qualisys
Be interesting to know their approach, I don't see any reference to custom Markersets in the documentation online...

## Our Language for this problem space
Since all the obvious and useful English words have multiple uses and meanings across different systems or domains, I've decided to start from scratch using Latin.  _(Slightly influenced by one of my collaborators being Italian)_.  Some terms are (or should) be fairly universal, such as 'Subject'.

### Subject
The actual thing we are MoCaping.  This could be Andy Serkis, a clapperboard, Betty the Dog, or a WWI Tank made from plumbing supplies and apple boxes.  As I've often said, if you can put a marker on it, I can MoCap it.

### Bodyplan
This is the physical arrangement of bones and muscle that is a `Subject` (I'm discounting Props for this definition).  In MoCap we are using whatever evidence of these bones we can reliably and repeatably find - `Landmarks` - to estimate or imply the underlying skeleton's position, size, and shape.

### Landmarks
Typically these are Bony protuberances that can be indexed by touching ('Manual Palpation') in order to place a Marker in the same place across a range of different `Subjects`.

### Markerset
This is the configuration of Markers attached to a `Subject`.  For Biological `Subjects` we will typically place markers on `Landmarks`, these are the link between the physical `Bodyplan`, and the 'virtual' representation of it the `Osseus`.

### Exemplorum
This is a "Template" definition of Skeleton, Marker Attachment, Solving parameters, and Fitting parameters.  So we will create one for a human, and have the option for creating lower complexity `Exemplorums` for Props.  This should also be flexible enough to allow creatures to be captured, or complex articulating props.  A new `Exemplorum` is needed for new classes of Subject: Human, Dog, Horse, Articulated Props.  For simple Props (Rigids), these could be encompassed by a single Prototypical `Exemplorum`.

### Osseus
A Skeleton definition, it may also encode the marker connectivity to skeleton segments.

### Junctura
Reserved for 'Linkage' type application.

### Praecepta
The Rules for 'Fitting' an `Exemplorum` to a `Subject`.

### Convenio
Reserved for 'Fitting' type application.

### Certae
The 'thing' that Identifies a `Subject` (a Performer or Prop).  This might be manually or automatically defined 'sticks', 'linkages', or the 'pattern'.  I previously called it the 'Figureprint'.  In addition to marker distance statistics, we could also search for groups of markers that move in a strongly rigid manner and look for some identifying feature about these groups (`Congregio`?) (like the stupid-ass Vicon Cluster plate, except it's part of the subject - say the head or the shoes).

### Scopum
The `Subject` specific 'fitted' `Exemplorum`.  So a Skeleton that is scaled to the `Bodyplan` of the performer, marker offsets from the fitted joint centres, the Certae, and then Subject specific information such as export name, and mapping to export skeleton.  _The thing which is sought_.
