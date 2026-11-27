for v, then n is included in the slice. If statement fragment n is a usage node for v, then n is not included in the slice. P-uses and C-uses of other variables (not the v in the slice set V) are included to the extent that their execution affects the value of the variable v. As a guideline, if the value of v is the same whether a statement fragment is included or excluded, exclude the statement fragment.

L-use and I-use variables are typically invisible outside their modules, but this hardly precludes the problems such variables often create. Another judgment call: here (with some peril), we choose to exclude these from the intent of "contribute." Thus, O-use, L-use, and I-use nodes are excluded from slices.

# ## 10.2.1 Example

The commission problem is used in this book because it contains interesting data flow properties, and these are not present in the triangle problem (or in NextDate). Follow these examples while looking at the source code for the commission problem that we used to analyze in terms of define-use paths.

Slices on the locks variable show why it is potentially fault-prone. It has a P-use at node 14 and a C-use at node 16 and has two definitions, the I-defs at nodes 13 and 19.

```
S7: S(locks, 13) = {13}
S8: S(locks, 14) = {13, 14, 19, 20}
S9: S(locks, 16) = {13, 14, 19, 20}
S4: S(locks, 19) = {19}
```

The slices for stocks and barrels are boring. Both are short, definition clear paths contained entirely within a loop, so they are not affected by iterations of the loop. (Think of the loop body as a DD-Path.)

```
S5: S(stocks, 15) = {13, 14, 15, 19, 20}
S6: S(stocks, 17) = {13, 14, 15, 17, 19, 20}
S7: S(barrels, 15) = {13, 14, 15, 17, 19, 20}
S8: S(barrels, 18) = {13, 14, 15, 18, 19, 20}
```

The next four slices illustrate how repetition appears in slices. Node 10 is an A-def for totalLocks, and node 16 contains both an A-def and a C-use. The remaining nodes in S10, {13, 14, 19, and 20} pertain to the while-loop controlled by locks. Slices S10 and S11 are equal because nodes 21 and 27 are, respectively, an O-use and a C-use of totalLocks.

```
S9: S(totalLocks, 10) = {10}
S10: S(totalLocks, 16) = {10, 13, 14, 16, 19, 20}
S11: S(totalLocks, 21) = {10, 13, 14, 16, 19, 20}
```

The slices on totalStocks and totalBarrels are quite similar. They are initialized by A-defs at nodes 11 and 12 and then are redefined by A-defs at nodes 17 and 18. Again, the remaining nodes (13, 14, 19, and 20) pertain to the while-loop controlled by locks.