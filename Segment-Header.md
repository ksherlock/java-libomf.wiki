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
| ...    |     |  |
| $0024  | ...    | Segment name |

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
| ...    | ...  | Load name |
| ...    | 10   | Segment name |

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
| ...    | ...  | Load name |
| ...    | 10   | Segment name |


## Type (version 0/1)
| | | 
|-|-|
| $00 | Code Segment |
| $01 | Data Segment |
| $02 | [[Jump-Table Segment]] |
| $04 | [[Pathname Segment]] |
| $08 | Library Dictionary Segment |
| $10 | [[Initialization Segment]] |
| $11 | Absolute-Bank Segment |
| $12 | [[Direct Page/Stack Segment]] |