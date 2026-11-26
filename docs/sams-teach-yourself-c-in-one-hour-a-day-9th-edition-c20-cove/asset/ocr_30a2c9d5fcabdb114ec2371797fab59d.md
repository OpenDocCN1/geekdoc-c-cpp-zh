```
49:  linkInts3.insert(linkInts3.end(),
50:         linkInts2.begin(), linkInts2.end()));
51:
52:  cout << "The contents of list 3 after inserting ";
53:  cout << "the contents of list 2 at the end: " << endl;
54:  DisplayContents(linkInts3);
55:
56:  return 0;
57: }
```

# Output

The contents of list 1 after inserting elements:
1 2 3
The contents of list 2 after inserting '4' elements of a value:
0 0 0 0
The contents of list 3 after inserting the contents of list 1 at the begir
1 2 3
The contents of list 3 after inserting the contents of list 2 at the end:
1 2 3 0 0 0 0

# Analysis

begin() and end() are member functions that return iterators pointing to the beginning and
the end of the list, respectively. This is generally true for all STL containers, including
std::list. The list::insert() function accepts an iterator that marks the position before
which items are to be inserted. The iterator returned by the end() function, as used in Line
24, points to after the last element in the list. Therefore, Line 24 inserts integer value 3 before
the end as the last value. Line 32 indicates the initialization of a list with four elements placed
at the beginning—that is, at the front—each with the value 0. Lines 41 and 42 demonstrate the
use of the list::insert() function to insert elements from one list at the end of another.
Although this example inserts a list of integers into another list, the range inserted could as
well have been within the limits of a vector, supplied by begin() and end(), as also shown
in Listing 18.1, or a regular static array.

# Erasing Elements from a List

The list member function erase() comes in two overloaded forms: one that erases one
element given an iterator that points to it and another that accepts a range and therefore erases
a range of elements from the list. You can see the list::erase() function in action in
Listing 18.4, which demonstrates how you erase an element or a range of elements from a list.

# Input

Listing 18.4 Erasing Elements from a List