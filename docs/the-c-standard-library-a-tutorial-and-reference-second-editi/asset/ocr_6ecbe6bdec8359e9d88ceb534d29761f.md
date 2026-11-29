```
INSERT_ELEMENTS(coll1,1,9);
PRINT_ELEMENTS(coll1,"coll1: ");

// negate all elements in coll1
transform (coll1.begin(), coll1.end(), // source range
           coll1.begin(), // destination range
           negate<int>()); // operation
PRINT_ELEMENTS(coll1,"negated: ");

// transform elements of coll1 into coll2 with ten times their value
transform (coll1.cbegin(), coll1.cend(), // source range
           back_inserter(coll2), // destination range
           bind(multiplies<int>(),_1,10)); // operation
PRINT_ELEMENTS(coll2,"coll2: ");

// print coll2 negatively and in reverse order
transform (coll2.crbegin(), coll2.crend(), // source range
           ostream_iterator<int>(cout," "), // destination range
           [] (int elem){ // operation
           return -elem;
           });
cout << endl;
}
```

The program has the following output:

```
coll1: 1 2 3 4 5 6 7 8 9
negated: -1 -2 -3 -4 -5 -6 -7 -8 -9
coll12: -10 -20 -30 -40 -50 -60 -70 -80 -90
90 80 70 60 50 40 30 20 10
```

# Combining Elements of Two Sequences

OutputIterator

```
transform (InputIterator1 source1Beg, InputIterator1 source1End,
           InputIterator2 source2Beg,
           OutputIterator destBeg,
           BinaryFunc op)
```

+   Calls op(source1Elem, source2Elem) for all corresponding elements from the first source range [source1Beg,source1End) and the second source range starting with source2Beg and writes each result to the destination range starting with destBeg: