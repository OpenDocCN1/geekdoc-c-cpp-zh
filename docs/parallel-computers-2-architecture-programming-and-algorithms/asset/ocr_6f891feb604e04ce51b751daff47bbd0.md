are stored, e.g. registers, buffer memory, main memory, disc.

+   - O A two-dimensional or orthogonal memory.
+   - P A processor which is defined as any collection of units including an E unit but not including an I unit.
+   - S A switching unit which interconnects other units, such as a multistage omega switch. In most cases a switch would perform no computation on the user's data.
+   - U An unspecified unit. A symbol to be used when none of the above categories applies. The nature of the unit is specified by a comment in parentheses following the symbol. Examples might be various intermediate control units within a complex system.

(2) Pipelining is indicated by a lower case p following the symbol for the unit, or a structure enclosed in braces. This means that some or all of the operations or suboperations performed by the unit or structure are overlapped in time, e.g.

+   - Ip a pipelined instruction unit,
+   - Ep a pipelined execution unit,
+   - {E <--- M}p a structure in which the operations of memory read and memory write are overlapped.

(3) Vector instructions, if provided in the instruction set, may be indicated by a final lower case v in the symbol for an I unit. In the case of processor arrays, in which all instructions are operations on vectors, the symbol is understood and therefore omitted, e.g.

+   - Ipv a pipelined instruction unit with vector instructions,
+   - Iv a instruction unit with vector instructions that is not pipelined.

(4) Different units of the same kind can be distinguished by a final integer, for example:

+   - Ep1 pipelined execution unit number 1,
+   - Ep3 pipelined execution unit number 3.

(5) Substitution is encouraged, in order to promote clarity through a hierarchical notation. For example, the different types defined under rule (4) are to be defined in subsequent equations, separated by semicolons, e.g.

```
I[E1, E2]; E1 = ; E2 = .
```