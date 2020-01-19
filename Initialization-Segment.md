# Initialization Segment

The initialization segment is an optional segment in a load file. When the System Loader encounters an initialization segment during the initial loading of segments, it transfers control to the initialization segment. After the initialization segment returns control to the System Loader, the loader continues the normal initial load of the remaining segments in the load file. The segment type of the initialization segment is KIND = `$10`.

You might use an initialization segment, for example, to initialize the graphics environment of an application and to display a "splash screen" (such as a copyright message and company logo) for the duration of the program load.

The initialization segment does not have to be the first segment loaded, there may be more than one initialization segment, and an initialization segment can make references to other segments previously loaded.
The initialization segment must obey the following rules:

* It must not reference any segments not yet loaded.
* It must exit with an RTL instruction.
* It must not change the stack pointer.
* It must not use the current direct page. To avoid writing over a portion of the direct page being used by the loader, the initialization segment must allocate its own direct page if it needs direct-page space.

*Note: Initialization segments are reexecuted during the restart of an application from memory.*