ExpressLoad data is stored as the first segment.  It must have a segment name of (case insensitive) "ExpressLoad" or "~ExpressLoad" (preferred).  Previously, it may have checked for a segment kind of dynamic data but that was removed so the linker could generate it as a Skip Segment.

The segment body consists of a single `LCONST` record.



See Also:
* [Apple IIgs Technical Notes: #66: ExpressLoad Philosophy](http://umich.edu/~archive/apple2/technotes/tn/iigs/TN.IIGS.066)