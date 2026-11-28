```
```cpp
// find 99 in 12
auto pos2=12.before_begin();
for (auto pb=12.begin(); pb != 12.end(); ++pb2, ++pos2) {
    if (*pb2 == 99) {
        break; //found
    }
}

// splice 3 from 11 to 12 before 99
11.splice_after(pos2, 12, // destination
                pos1); // source

PRINT_ELEMENTS(11, "11: ");
PRINT_ELEMENTS(12, "12: ");
}
```
```

| Operation | Effect |
|---|---|
| c.unique() | Removes duplicates of consecutive elements with the same value |
| c.unique(op) | Removes duplicates of consecutive elements, for which op() yields true |
| c.splice_after(pos, c2) | Moves all elements of c2 to c right behind the iterator position pos |
| c.splice_after(pos, c2, c2pos) | Moves the element behind c2pos in c2 right after pos of forward list c (c and c2 may be identical) |
| c.splice_after(pos, c2, c2beg, c2end) | Moves all elements between c2beg and c2end (both not included) in c2 right after pos of forward list c (c and c2 may be identical) |
| c.sort() | Sorts all elements with operator < |
| c.sort(op) | Sorts all elements with op() |
| c.merge(c2) | Assuming that both containers contain the elements sorted, moves all elements of c2 into c so that all elements are merged and still sorted |
| c.merge(c2, op) | Assuming that both containers contain the elements sorted by the sorting criterion op(), moves all elements of c2 into c so that all elements are merged and still sorted according to op() |
| c.reverse() | Reverses the order of all elements |

Table 7.33. Special Modifying Operations for Forward Lists