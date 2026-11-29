```
// just to make sure...
if (coll1.value_comp() == coll2.value_comp()) {
    cout << "coll1 and coll2 have the same sorting criterion"
         << endl;
}
else {
    cout << "coll1 and coll2 have a different sorting criterion"
         << endl;
}
}
```

In this program, the class RuntimeCmp provides the general ability to specify, at runtime, the sorting criterion for any type. Its default constructor sorts in ascending order, using the default value normal. It is also possible to pass RuntimeCmp::reverse to sort in descending order.

The output of the program is as follows:

```
coll1: 1 2 4 5 6 7
coll2: 7 6 5 4 2 1
coll1: 7 6 5 4 3 2 1
coll1 and coll2 have the same sorting criterion
```

Note that coll1 and coll2 have the same type, which is not the case when passing less<> and greater<> as sorting criteria. Note also that the assignment operator assigns the elements and the sorting criterion, otherwise, an assignment would be an easy way to compromise the sorting criterion.