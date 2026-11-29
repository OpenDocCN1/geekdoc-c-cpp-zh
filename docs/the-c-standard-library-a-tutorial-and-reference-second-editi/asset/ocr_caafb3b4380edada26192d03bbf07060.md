```
INSERT_ELEMENTS(subcoll,3,6);

PRINT_ELEMENTS(coll, "coll: ");
PRINT_ELEMENTS(subcoll,"subcoll: ");

// search last occurrence of subcoll in coll
deque<int>::iterator pos;
pos = find_end (coll.begin(), coll.end(),
                subcoll.begin(), subcoll.end()); // range

// loop while subcoll found as subrange of coll
deque<int>::iterator coll_end(coll.end());
while (pos != end) {
    // print position of first element
    cout << "subcoll found starting with element "
         << distance(coll.begin(),pos) + 1
         << endl;

    // search next occurrence of subcoll
    end = pos;
    pos = find_end (coll.begin(), end,
                    subcoll.begin(), subcoll.end()); // subrange
}
}
```

The program has the following output:

coll:  1 2 3 4 5 6 7 1 2 3 4 5 6 7
subcoll: 3 4 5 6
subcoll found starting with element 10
subcoll found starting with element 3

For the second form of this algorithm, see the second example of search() on page 535. You can use find_end() in a similar manner.

# Search First of Several Possible Elements

```
InputIterator
find_first_of ( InputIterator beg, InputIterator end,
         ForwardIterator searchBeg, ForwardIterator searchEnd)
```