$E8 **MEM** - The operand is two absolute NUMLEN byte values specifying an absolute range of memory which must be reserved. This is intended for graphics use.

_n.b. - this op code is for use with 8-bit ORCA/M object files and is not used in the IIgs.  Documentation for the MEM assembler directive is as follows:_

> **MEM** Reserve Memory
>
>```
>   [lab]    MEM    expression,expression    [comment]
>```
>
> The operand for this directive is two absolute addresses, separated by a comma. The absolute addresses specify a range of memory that is to be reserved as a data area. The link editor will insure that subroutines are not placed in this range of memory. This is done by checking the length of each subroutine to see if it will enter a reserved area. If it does, it is started after the end of the reserved area. This directive is intended for use when the high resolution graphics pages are needed.