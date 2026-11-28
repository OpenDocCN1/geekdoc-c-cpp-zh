```
INSERT_ELEMENTS(coll,1,6);
PRINT_ELEMENTS(coll);

// print all partial sums
partial_sum (coll.cbegin(), coll.cend(),
             ostream_iterator<int>(cout," ")); // destination
cout << endl;

// print all partial products
partial_sum (coll.cbegin(), coll.cend(),
             ostream_iterator<int>(cout," "),
             multiplies<int>()); // operation
cout << endl;
}
```

The program has the following output:

1 2 3 4 5 6
1 3 6 10 15 21
1 2 6 24 120 720

See also the example of converting relative values into absolute values, and vice versa, on page 630.

# Converting Absolute Values into Relative Values

```
OutputIterator
adjacent_difference (InputIterator sourceBeg, InputIterator sourceEnd,
                     OutputIterator destBeg)
```

```
OutputIterator
adjacent_difference (InputIterator sourceBeg, InputIterator sourceEnd,
                     OutputIterator destBeg, BinaryFunOp op)
```

+   - The first form computes the difference of each element in the range [sourceBeg,sourceEnd) with its predecessor and writes the result to the destination range starting with destBeg.
+   - The second form calls op for each element in the range [sourceBeg,sourceEnd) with its predecessor and writes the result to the destination range starting with destBeg.
+   - The first element only is copied.
+   - Thus, for the values a1 a2 a3 a4 ... they compute and write either the values a1, a2 – a1, a3 – a2, a4 – a3, ... or the values a1, a2 op a1, a3 op a2, a4 op a3, ... respectively.