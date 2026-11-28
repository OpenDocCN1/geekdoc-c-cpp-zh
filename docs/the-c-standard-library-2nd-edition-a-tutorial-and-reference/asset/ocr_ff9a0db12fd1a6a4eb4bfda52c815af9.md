```
seq); // generates values
PRINT_ELEMENTS(coll);
// insert values from 42 to 45
generate_n (back_inserter(coll), // start
4, // number of elements
IntSequence(42)); // generates values
PRINT_ELEMENTS(coll);
// continue with first sequence
// - pass function object by value
// so that it will continue with 5 again
generate_n (back_inserter(coll), // start
4, // number of elements
seq); // generates values
PRINT_ELEMENTS(coll);
// continue with first sequence again
generate_n (back_inserter(coll), // start
4, // number of elements
seq); // generates values
PRINT_ELEMENTS(coll);
}
```

The program has the following output:

```
2 3 4 5
2 3 4 5 43 44 45 46
2 3 4 5 43 44 45 46 6 7 8 9
2 3 4 5 43 44 45 46 6 7 8 9 6 7 8 9
```

In the first call of generate_n(), the function object seq is passed by reference. To do this, the template arguments are qualified explicitly:

```
generate_n<back_insert_iterator<list<int>>,
int, IntSequence&>(back_inserter(coll), // start
4, // number of elements
seq); // generates values
```

As a result, the internal value of seq is modified after the call, and the second use of seq by the third call of generate_n() continues the sequence of the first call. However, this call passes seq by value:

```
generate_n (back_inserter(coll), // start
4, // number of elements
seq); // generates values
```

Thus, the call does not change the state of seq. As a result, the last call of generate_n() continues the sequence with value 5 again.