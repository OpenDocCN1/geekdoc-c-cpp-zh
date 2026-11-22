| Instruction | Arguments | Description |
|---|---|---|
| DELTA | [A,X],C,Z | Delta or numerical differentiation: C_i = (A_{i+1} - A_i) |
| DOTV | [A,X],[B,Y],C,Z | Double-length dot product (sum A_i B_i) stored in registers C and C+1. |
| SUM | [A,X],C,Z | Sum of elements of A (double-length) to registers C and C+1. |
| VREVV | [A,X],C,Z | Transmit vector A to C with its elements in reverse order. |

The operations of periodic or random scatter and gather (see §2.2.4) are performed by single instructions on the CYBER 205. They apply to items or groups moved to or from either main memory or the register file. Examples are:

+   - VTOVX [A,X],B,C Vector to indexed vector transmission B -> C indexed by A
+   - VXTOV [A,X],B,C Indexed vector to vector transmission B indexed by A -> C

Index lists that are used above may be generated in any convenient way; however a special search instruction is provided that can be useful for this purpose, for example:

SRCHEQ A,B,C,Z Search for equality and form index list. A_n is compared with all elements of B until equality is found. The number of unsuccessful comparisons before the 'hit' is entered into C_n. This is repeated for all elements of A. The counts C_n are in fact the indices of the elements C_n satisfying the condition of equality. The comparison may be limited to certain elements by the control vector Z.

Another form of the search instruction provides a single index, for example:

SELLT [A,X],[B,Y],C,Z Select on less than conditions: the corresponding elements of A and B are compared in turn starting with the first element. The index of the first pair to satisfy the condition (here A_n < B_n) is placed in the register C. Element pairs are skipped or included according to the bits in the control vector Z.