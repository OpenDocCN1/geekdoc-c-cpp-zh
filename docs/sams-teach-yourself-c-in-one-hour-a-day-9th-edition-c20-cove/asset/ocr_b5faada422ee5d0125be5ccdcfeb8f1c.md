```
17: // Check if found...
18: if(elementFound != setInts.end())
19: cout << "Element " << *elementFound << " found!" << endl;
20: else
21: cout << "Element not found in set!" << endl;
22:
23: // finding another
24: auto anotherFind = setInts.find(12345);
25:
26: // Check if found...
27: if(anotherFind != setInts.end())
28: cout << "Element " << *anotherFind << " found!" << endl;
29: else
30: cout << "Element 12345 not found in set!" << endl;
31:
32: return 0;
33: }
```

# Output

-1
43
78
124
Element -1 found!
Element 12345 not found in set!

# Analysis

Lines 15 through 21 display the use of the find() member function. find() returns an iterator that needs to be compared against end(), as shown in Line 18, to verify whether an element was found. If the iterator is valid, you can access the value it points to by using *elementFound.

> **Note**
> The example in Listing 19.3 works correctly for a multiset, too; that is, if Line 6 is a multiset instead of a set, it does not change the way the application works. A multiset may hold multiple elements of the same value at contiguous locations, and you can access them by using the iterator returned by find(), and advancing it count() - 1 times to access all elements with a particular value. The member method count() was demonstrated in Listing 19.2.

# Erasing Elements in an STL set or multiset Container