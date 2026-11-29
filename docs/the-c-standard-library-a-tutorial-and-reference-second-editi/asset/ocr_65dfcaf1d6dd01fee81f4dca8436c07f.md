```
list<int>::iterator end = remove (coll.begin(), coll.end(),
3);
// print resulting elements of the collection
copy (coll.begin(), end,
ostream_iterator<int>(cout," "));
cout << endl;

// print number of removed elements
cout << "number of removed elements: "
<< distance(end,coll.end())<< endl;

// remove 'removed' elements
coll.erase (end, coll.end());

// print all elements of the modified collection
copy (coll.cbegin(), coll.cend(),
ostream_iterator<int>(cout," "));
cout << endl;
}

In this version, the return value of remove() is assigned to the iterator end:

list<int>::iterator end = remove (coll.begin(), coll.end(),
3);

This is the new logical end of the modified collection after the elements are "removed." You can use this return value as the new end for further operations:

copy (coll.begin(), end,
ostream_iterator<int>(cout," "));

Note that you have to use begin() here rather than cbegin() because end is defined a nonconstant iterator, and the begin and end of a range have to get specified by the same types.

Another possibility is to process the number of "removed" elements by processing the distance between the "logical" and the real end of the collection:

cout << "number of removed elements: "
<< distance(end,coll.end())<< endl;

Here, a special auxiliary function for iterators, distance(), is used. It returns the distance between two iterators. If the iterators were random-access iterators, you could process the difference directly with operator -. However, the container is a list, so it provides only bidirectional iterators. See Section 9.3.3, page 445, for details about distance(). 

If you really want to remove the "removed" elements, you must call an appropriate member function of the container. To do this, containers provide the erase() member function, which removes all elements of the range that is specified by its arguments:

coll.erase (end, coll.end());
```