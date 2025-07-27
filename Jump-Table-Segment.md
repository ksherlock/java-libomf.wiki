# Jump-Table Segment

The jump-table segment, when used, is the segment of a load file that contains the calls to the System Loader to load dynamic segments. Each time the linker comes across a statement that references a label in a dynamic segment, it generates an entry in the jump- table segment for that label (it also creates an entry in the relocation dictionary). The entry in the jump-table segment contains the file number, segment number, and offset of the reference in the dynamic segment, plus a call to the System Loader to load the segment. The relocation dictionary entry provides the information the loader needs to patch a call to the jump-table segment into the memory image.

The segment type of the jump-table segment is KIND = `$02`. There is one jump-table segment per load file; it is a static segment, and it is loaded into memory at program boot time at a location determined by the Memory Manager, The System Loader maintains a list, called the jump-table directory (or just the jump table), of the jump-table segments in memory.

Each entry in the jump-table segment corresponds to a call to an external (intersegment) routine in a dynamic segment. The jump-table segment initially contains entries in the unloaded state. When the external call is encountered during program execution, a jump to the jump-table segment occurs. The code in the jump-table segment entry, in turn, jumps to the System Loader. The System Loader figures out which segment is referenced and loads it. Next, the System Loader changes the entry in the jump-table segment to the loaded state. The entry stays in the loaded state as long as the corresponding segment is in memory. If the application tells the System Loader to unload a segment, all jump-table segment entries that reference that segment are changed to their unloaded states.

## Unloaded State

The unloaded state of a jump-table segment entry contains the code that calls the System Loader to load the needed segment. An entry contains the following fields:

* user ID (two bytes)
* load-file number (two bytes)
* load-segment number (two bytes)
* load-segment offset (four bytes)
* `JSL` to jump-table load function (four bytes)

The user ID field is reserved for the identification number assigned to the program by the UserID Manager; until initial load time, this field is 0. The load-file number, load-segment number, and load-segment offset refer to the location of the external reference. The rest of the entry is a call to the System Loader jump-table load function (an internal routine), The user ID and the address of the load function are patched by the System Loader during initial load. See Chapter 8 for information about the jump-table load function. A load-file number of 0 indicates that there are no more entries in this jump-table segment. (There may be other jump-table segments for this program, however—each load file that is part of a program has its own jump-table segment.)

## Loaded State

The loaded state of a jump-table segment entry is identical to the unloaded state except that the `JSL` to the System Loader jump-table load function is replaced by a `JML` to the external reference. A loaded entry contains the following fields:

* user ID (two bytes)
* load-file number (two bytes)
* load-segment number (two bytes)
* load-segment offset (four bytes)
* `JML` to external reference (four bytes)

*Note: In versions 1.0 and 2.0 of the OMF, the jump-table segment starts with eight bytes of zeros. In future versions of the OMF, these 0's may be eliminated.*

*Note: The final entry (with a file number of zero) is usually truncated to 4 bytes (user ID / file number).

### On Disk State:

```
User ID: $0000
File Number: $0001
Segment Number: $0010
Offset: $00123456
Code: jsl $000000
```

### Unloaded State:

```
User ID: $xxxx
File Number: $0001
Segment Number: $0010
Offset: $00123456
Code: jsl $yyyyyy
```
(where $xxxx is the user ID and $yyyyyy is a GS/OS loader function)

### Loaded State
```
User ID: $xxxx
File Number: $0001
Segment Number: $0010
Offset: $00123456
Code: jml $zzzzzz
```
(where $xxxx is the user ID and $zzzzzz is the loaded segment number + offset)








```

 
