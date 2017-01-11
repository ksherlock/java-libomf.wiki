ExpressLoad data is stored as the first segment.  It must have a segment name of (case insensitive) "ExpressLoad" or "~ExpressLoad" (preferred).  Previously, it may have checked for a segment kind of dynamic data but that was removed so the linker could generate it as a Skip Segment.

The segment body consists of a single `LCONST` record.

Header
------
| Offset | Size | Comment
|--------|------| ---------|
| $0000  | 4    | reserved - used for a linked list |
| $0004  | 2    | number of entries - 1 |

Header Entry Table
------------------

For each segment: (segments are re-arranged to put static segments first)

|Offset|Size|Comment
|------|----| ---------|
|$0000 | 2  | relative segment offset |
|$0002 | 2  | flags - reserved  |
|$0004 | 4  | handle - reserved |

Segment Number Conversion Table
-------------------------------
For each segment:

|Offset|Size|Comment
|------|----| ---------|
|$0000 | 2  | actual segment number |


Segment Headers
---------------

For each segment:

|Offset|Size|Comment
|------|----| ---------|
|$0000 | 4  | `LCONST` file mark |



See Also:
* [Apple IIgs Technical Notes: #66: ExpressLoad Philosophy](http://umich.edu/~archive/apple2/technotes/tn/iigs/TN.IIGS.066)