$E7 **GEQU** - The operand is a `LABLEN` byte name, followed by three fields, followed by an expression.

The first field is the length attribute; it is a one-byte value in OMF versions 0 and 1, and a two-byte value in OMF version 2. If the value exceeds 255 in OMF version 0 or 1, or 65535 in OMF version 2, the value is set to 255 or 65535, respectively. This value indicates a field overflow.

The second value is a one-byte value. It is the type attribute for the label, and corresponds exactly to the type attribute used by the assembler.

The last field is a one-byte private flag, which indicates if the name is visible outside of the object module in which it appears (the value is zero) or only in the object file (the value is one).

The value of the label is set to the value of the expression. See [[EXPR]] for a description of an expression. 

*In version 0 of the OMF, this expression was always represented as a `NUMLEN` byte constant value.*