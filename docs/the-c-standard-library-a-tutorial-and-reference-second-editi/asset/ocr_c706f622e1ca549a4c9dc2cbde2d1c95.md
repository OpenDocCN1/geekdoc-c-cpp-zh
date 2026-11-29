```
transform (coll.begin(), coll.end(), // source
               coll.begin(), // destination
               negate<int>()); // operation
PRINT_ELEMENTS(coll,"negated: ");

// square all values in coll
transform (coll.begin(),coll.end(), // first source
           coll.begin(), // second source
           coll.begin(), // destination
           multiplies<int>()); // operation
PRINT_ELEMENTS(coll,"squared: ");
}
```

First, the header for the predefined function objects is included: <functional>

```
#include <functional>
```

Then, two predefined function objects are used to negate and square the elements in coll. In

```
transform (coll.begin(), coll.end(), // source
           coll.begin(), // destination
           negate<int>()); // operation
```

the expression negate<int>() creates a function object of the predefined class template negate<> that simply returns the negated element of type int for which it is called. The transform() algorithm uses that operation to transform all elements of the first collection into the second collection. If source and destination are equal, as in this case, the returned negated elements overwrite themselves. Thus, the statement negates each element in the collection.

Similarly, the function object multiplies is used to square all elements in coll:

```
transform (coll.begin(), coll.end(), // first source
           coll.begin(), // second source
           coll.begin(), // destination
           multiplies<int>()); // operation
```

Here, another of the transform() algorithm combines elements of two collections by using the specified operation and writes the resulting elements into the third collection. Again, all collections are the same, so each element gets multiplied by itself, and the result overwrites the old value.

Thus, the program has the following output:

```
initialized: 1 2 3 5 7 11 13 17 19
negated: -1 -2 -3 -5 -7 -11 -13 -17 -19
squared: 1 4 9 25 49 121 169 289 361
```