$F5 **cRELOC** - This record is the compressed version of the [[RELOC]] record. It is identical to the [[RELOC]] record, except that the offsets are 2 bytes long rather than 4 bytes. The [[cRELOC]] record can be used only if both offsets are less than $FFFF (65535). The following example compares a [[RELOC]] record and a [[cRELOC]] record for the same reference (for an explanation of each line of these records, see the discussion of the [[RELOC]] record):

| RELOC | cRELOC | |
|:---------|:------------|:--|
|$E2 | $F5 | Operation code
|$02 | $02 | number of bytes to be relocated
|$00 | $00 | bit shift operator
|$00000401 | $0401 | offset value from start of segment
|$00000039 | $0039 | value if segment started at $000000
| (11 bytes) | (7 bytes) |