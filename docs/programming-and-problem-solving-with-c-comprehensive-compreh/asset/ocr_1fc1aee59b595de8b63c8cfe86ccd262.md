The set type provides a default constructor that creates an empty set. A second form of constructor follows the pattern of the sequence containers, in which another container or an array can be used to initialize the set. Of course, any duplicate elements in the container are not inserted into the set. A straight copy constructor that takes another set as a parameter is available for creating a duplicate set.

In addition to the class methods in the preceding table, three of the algorithms described in Section 17.4 apply to set: set_difference, set_intersection, and set_union. Keep in mind that you must include <algorithm> to use these algorithms, and they are called like traditional functions, rather than object methods. The example program later in this section demonstrates the use of set_difference. All of the set algorithms use the same arrangement of five parameters, all of which are iterators: set_difference(start1, end1, start2, end2, output);

The first two iterators specify a range in the first set, the next two specify a range in the second set, and the last points to the beginning of the place where the result set should be placed.

Oddly enough, the set algorithms are not designed to output their results directly as a value of class set. Instead, they were written to be more generally applicable to other containers, so their output can't go directly into a set. (You can write the result directly to a vector, for example.) Another function template in the <iterator> package of algorithms, inserter, must be used to force the set algorithms to generate their output in a way that enables a set to insert the output into itself. The inserter takes two arguments: the destination container, followed by an iterator that points to the place where the insertion should occur. Because set picks its own insertion point, it doesn't matter what the second value is, as long as it points to a place in the set. We can use begin or end, for example.

```
set_difference(set1.begin(), set1.end(), // First set
set2.begin(), set2.end(), // Second set
inserter(set3, set3.end())); // Result set
```

In this example, set3 contains all of the elements of set1 that are not found in set2. We've shown this behavior as a void function call. In reality, each of the set algorithms returns an iterator pointing to the end of the result. Because we don't need this result in our example, we simply let the return value be discarded.

Here is a sample program using set: