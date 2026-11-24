![](bbox=[0.26, 0.13, 0.85, 0.38])

Figure 2.27 Pictorial representation of the CFSM of Figure 2.26. Reduce actions are not shown.

| Top-of-stack state | sl | s | e | t | f | ao | mo | id | lit | r | u | := | ( | ) | + | - | * | / | $$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | s2 | b3 | - | - | - | - | - | s3 | - | s1 | s4 | - | - | - | - | - | - | - | - | - |
| 1 | - | - | - | - | - | - | - | b5 | - | - | - | - | - | - | - | - | - | - | - |
| 2 | - | b2 | - | - | - | - | - | s3 | - | s1 | s4 | - | - | - | - | - | - | - | - | b1 |
| 3 | - | - | - | - | - | - | - | - | - | - | - | s5 | - | - | - | - | - | - | - |
| 4 | - | s6 | s7 | b9 | - | - | b12 | b13 | - | - | s8 | - | - | - | - | - | - | - | - |
| 5 | - | s9 | s7 | b9 | - | - | b12 | b13 | - | - | s8 | - | - | - | - | - | - | - | - |
| 6 | - | - | - | - | s10 | - | r6 | - | r6 | r6 | - | - | b14 | b15 | - | - | - | r6 |
| 7 | - | - | - | - | - | s11 | r7 | - | r7 | r7 | - | - | r7 | r7 | r7 | b16 | b17 | r7 |
| 8 | - | s12 | s7 | b9 | - | - | b12 | b13 | - | - | s8 | - | - | - | - | - | - | - |
| 9 | - | - | - | - | s10 | - | r4 | - | r4 | r4 | - | - | - | b14 | b15 | - | - | r4 |
| 10 | - | - | - | s13 | b9 | - | - | b12 | b13 | - | - | s8 | - | - | - | - | - | - |
| 11 | - | - | - | - | b10 | - | - | b12 | b13 | - | - | s8 | - | - | - | - | - | - |
| 12 | - | - | - | - | s10 | - | - | - | - | - | - | b11 | b14 | b15 | - | - | - | - |
| 13 | - | - | - | - | s10 | s11 | r8 | - | r8 | r8 | - | - | r8 | r8 | r8 | b16 | b17 | r8 |

Figure 2.28 SLR(1) parse table for the calculator language. Table entries indicate whether to shift (s), reduce (r), or shift and then reduce (b). The accompanying number is the new state when shifting, or the production that has been recognized when (shifting and) reducing. Production numbers are given in Figure 2.25. Symbol names have been abbreviated for the sake of formatting. A dash indicates an error. An auxiliary table, not shown here, gives the left-hand-side symbol and right-hand-side length for each production.