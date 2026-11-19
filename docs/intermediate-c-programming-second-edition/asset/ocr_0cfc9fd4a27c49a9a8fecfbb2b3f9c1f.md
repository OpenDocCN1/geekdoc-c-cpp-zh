```
ptr -> next = r;
return head;
}
```

# ## 20.3 Sparse Arrays

Arrays are widely used, but sometimes most of the elements are zeros. These are called *sparse arrays*. Sparse arrays are common when analyzing high-dimensional data. Table 20.1 shows an example. A store keeps records of customers' purchase history. Customer 1 has bought product A 3 times, product E 5 times, and product J 6 times. Customer 3 has bought product B 9 times, product G 7 times, and product I twice. Customer 2 has never bought products A, B, G, H, I, or J from this store.

| customer | A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 3 | 0 | 0 | 0 | 5 | 0 | 0 | 2 | 0 | 6 |
| 2 | 0 | 0 | 1 | 5 | 2 | 1 | 0 | 0 | 0 | 0 |
| 3 | 0 | 9 | 2 | 0 | 0 | 0 | 7 | 1 | 2 | 5 |

Such a purchase record can be organized as an array; the customers are the indexes and the purchase history is the array's elements. Storing these elements as typical arrays would waste too much memory because many elements are zeros. This problem writes a program managing sparse arrays: Each node stores one pair of index and value. The program reads two sparse arrays from two files, merges the arrays, and stores the new array in a file. Merging follows these rules: (1) If an index exists in only one array, then this element is added to the new array. (2) If the same index exists in both arrays, the values are added. If the value is zero, then the element is deleted. The indexes stored in one of the two source files are not necessarily sorted. We can assume that within each input file the indexes are distinct.

| | index | 0 | 102 | 315 |
|---|---|---|---|---|
| Array 1 | value | 5 | -5 | 8 |
| Array 2 | index | | 11 | 102 | 315 |
| | value | | 2 | 5 | 2 |
| Merged | index | 0 | 11 | 315 |
| | value | 5 | 2 | 10 |

Table 20.2 illustrates what happens when two sparse arrays are merged. The indexes 0 and 11 exist in only one of the original files. Thus, the new list keeps these two indexes and the values. The index 102 exists in both original files. This index is not in the new array because the value becomes zero after the two arrays are merged. The index 315 appears in both arrays with values 8 and 2. The merged array has a value 10. To test this implementation, we want to read sparse arrays from disk. Each line of the file contains two integers: index and value. The two integers are separated by space. The header file is shown below and it declares four functions: