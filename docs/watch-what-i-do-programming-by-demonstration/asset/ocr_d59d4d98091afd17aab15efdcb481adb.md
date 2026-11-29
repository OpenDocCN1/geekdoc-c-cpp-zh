Table 2 illustrates the generalization of the enriched HLEs. The AideEvent Manager finds a first loop by coalescing steps 3/6/9, 4/7/10 and 5/8/11, and a second loop by coalescing steps 12/13/14. Each step is stored in a list corresponding to the trace, the loops being represented by sublists. In this case, the list is:

```
(Deselect All Select (AddSelect Connect Deselect) (AddSelect))
```

In the latter loop (see the last line of Table 2), the generalization of the “from beg.” context argument is that:

+   - objects from the second position up to the fourth in the selection list (when starting from the beginning) are being successively selected;

whereas the generalization of the “from end” argument is that:

+   - objects from the third position down to the first in the selection list (when starting from the end) are being successively selected.

By combining both generalized indexes when replaying this HLE, the AideEvent Manager will issue events selecting objects whose position goes from the second one to the last one in the selection list (starting from the beginning).

Table 2. Generalization of the Star Macro trace. “2 to lnArgLst 1” stands for “2 to length Argument List by 1”.

| steps coalesced | event name | index in argument list |
| | | from beg. | from end |
| 1 | Deselect All | | |
| 2 | Select | 1 to 1 by 0 | 4 to 4 by 0 |
| 3 6 9 | Add Select | 2 to 4 by 1 | 3 to 1 by -1 |
| 4 7 10 | Connect | | |
| 5 8 11 | Deselect | 2 to 4 by 1 | 3 to 1 by -1 |
| 12 13 14 | Add Select | 2 to 4 by 1 | 3 to 1 by -1 |

const: 1
2 to lnArgLst 1
2 to lnArgLst 1
2 to lnArgLst 1