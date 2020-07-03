# Segment Header

## Version 0:

| Offset | Size | Field | |
|--------|------| ---------|----|
| $0000  | 4    | Block count |
| $0004  | 4    | Reserved space |
| $0008  | 4    | Length |
| $000c  | 1    | Type |
| $000d  | 1    | Label length |
| $000e  | 1    | Number length |
| $000f  | 1    | Version | *0* |
| $0010  | 4    | Bank size |
| $0014  | 4    | Origin |
| $0018  | 4    | Alignment |
| $001c  | 1    | Number sex |
| $001d  | 7    | Unused |
| $0024  | 10   | Segment name |

Version 0 is used by 8-bit ORCA/M 4.0.

## Version 1:

| Offset | Size | Field | |
|--------|------| ---------|----|
| $0000  | 4    | Block count |
| $0004  | 4    | Reserved space |
| $0008  | 4    | Length |
| $000c  | 1    | Type |
| $000d  | 1    | Label length |
| $000e  | 1    | Number length |
| $000f  | 1    | Version  | *1* |
| $0010  | 4    | Bank size |
| $0014  | 4    | Unused |
| $0018  | 4    | Origin |
| $001c  | 4    | Alignment |
| $0020  | 1    | Number sex |
| $0021  | 1    | LC bank |
| $0022  | 2    | Segment number |
| $0024  | 4    | Entry |
| $0028  | 2    | Displacement name |
| $002a  | 2    | Displacement data |
| ...    | ...  |
| ...    | 10   | Load name |
| ...    | ...  | Segment name |


Version 1 is used by 8-bit ORCA/M 4.1 and early version of 16-bit ORCA/M and APW.

## Version 2.1:

| Offset | Size | Field | |
|--------|------| ---------|----|
| $0000  | 4    | Byte count |
| $0004  | 4    | Reserved space |
| $0008  | 4    | Length |
| $000c  | 1    | Unused |
| $000d  | 1    | Label length |
| $000e  | 1    | Number length |
| $000f  | 1    | Version | *2* |
| $0010  | 4    | Bank size |
| $0014  | 2    | Kind |
| $0016  | 2    | Unused |
| $0018  | 4    | Origin |
| $001c  | 4    | Alignment |
| $0020  | 1    | Number sex |
| $0021  | 1    | Unused |
| $0022  | 2    | Segment number |
| $0024  | 4    | Entry |
| $0028  | 2    | Displacement name |
| $002a  | 2    | Displacement data |
| $002c  | 5    | Temp origin | *optional* |
| ...    | ...  |
| ...    | 10   | Load name |
| ...    | ...  | Segment name |

Version 2.1 is identical to version 2 but contains the Temp origin field (used by MPW IIgs cross development utilities).  As the displacement name/data fields will be accurate no special handling is needed.

## Type (version 0/1)

### Bit 0-4:

| | | 
|-|-|
| $00 | Code Segment |
| $01 | Data Segment |
| $02 | [[Jump-Table Segment]] |
| $04 | [[Pathname Segment]] |
| $08 | [[Library Dictionary Segment]] |
| $10 | [[Initialization Segment]] |
| $11 | Absolute-Bank Segment |
| $12 | [[Direct Page/Stack Segment]] |

### Bit 5-7:

| | | 
|-|-|
| 5 | 1 = position independent |
| 6 | 1 = private |
| 7 | 0 = static; 1 = dynamic |

## Kind (version 2.1)

### Bit 0-4:

| | | 
|-|-|
| $00 | Code Segment |
| $01 | Data Segment |
| $02 | [[Jump-Table Segment]] |
| $04 | [[Pathname Segment]] |
| $08 | [[Library Dictionary Segment]] |
| $10 | [[Initialization Segment]] |
| $12 | [[Direct Page/Stack Segment]] |

### Bit 5-15:

| | | 
|-|-|
| 8 | 1 = bank relative segment |
| 9 | 1 = skip segment |
| 10 | 1 = reload segment |
| 11 | 1 = absolute bank segment |
| 12 | 1 = cannot be loaded in special memory |
| 13 | 1 = position independent |
| 14 | 1 = private |
| 15 | 0 = static; 1 = dynamic |


## Number Sex

| | |
|-|-|
| 0 | Little Endian |
| 1 | Big Endian |

