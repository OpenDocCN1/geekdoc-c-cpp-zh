# TABLE 21-10 Various Operations Specific to a list Container (continued)

| Expression | Description |
| :--- | :--- |
| `listCont1.splice(pos, listCont2)` | All of the elements of listCont2 are moved to listCont1 before the position specified by the iterator pos. After the operation, listCont2 is empty. |
| `listCont1.splice(pos, listCont2, pos2)` | All of the elements starting at pos2 of listCont2 are moved to listCont1 before the position specified by the iterator pos. |
| `listCont1.splice(pos, listCont2, beg, end)` | All of the elements in the range beg...end-1 of listCont2 are moved to listCont1 before the position specified by the iterator pos. Both beg and end are iterators. |
| `listCont.sort()` | The elements of listCont are sorted. The sort criteria is <. |
| `listCont.sort(oper)` | The elements of listCont are sorted. The sort criteria is specified by oper. |
| `listCont1.merge(listCont2)` | Suppose that the elements of listCont1 and listCont2 are sorted. This operation moves all of the elements of listCont2 into listCont1. After this operation, the elements in listCont1 are sorted. Moreover, after this operation, listCont2 is empty. |