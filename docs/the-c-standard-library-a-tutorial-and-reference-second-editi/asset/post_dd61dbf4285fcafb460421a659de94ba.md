
Now, if we print all elements, the order might be different because the order is undefined. The only guarantee is that duplicates, which are possible because a `multiset` is used, are grouped together in the order of their insertion. Thus, a possible output might be:

```
Paris Toronto Chicago New York Frankfurt Frankfurt Hanover Braunschweig
```

Any insertion can change this order. In fact, any operation that causes rehashing can change this order. So, after inserting a couple more values, the output might be as follows:

```
London Hanover Braunschweig Frankfurt New York Chicago Munich Braunschweig Toronto Paris
```

What happens depends on the rehashing policy, which can be influenced in part by the programmer. For example, you can reserve enough room so that rehashing won't happen up to a specific number of elements. In addition, to ensure that you can delete elements while processing all elements, the standard guarantees that deleting elements does not cause a rehashing. But an insertion after a deletion might cause rehashing. For details, see Section 7.9, page 355.

In general, associative and unordered containers provide the same interface. Only declarations might differ, and unordered containers provide special member functions to influence the internal behavior or to inspect the current state. Thus, in the example presented here, only the header files and types differ from the corresponding example using an ordinary multiset, which was introduced in Section 6.2.2, page 177.

Again, before C++11, you needed iterators to access the elements. See Section 6.3.1, page 193, for an example.

## Examples of Using Unordered Maps and Multimaps

The example presented for multimaps on page 179 also works for an unordered multimap if you replace `map` by `unordered_map` in the include directive and `multimap` by `unordered_multimap` in the declaration of the container:

```
#include <unordered_map>
...
unordered_multimap<int,string> coll;
...
```

The only difference is that the order of the elements is undefined. However, on most platforms, the elements will still be sorted because as a default hash function, the modulo operator is used. Thus, a sorted order is also a valid undefined order. However, that's not guaranteed, and if you add more elements, the order will be different.

Here is another example using an unordered map. In this case, we use an unordered map where the keys are strings and the values are doubles:

```
// stl/unorderedmap1.cpp

#include <unordered_map>
#include <string>
#include <iostream>
using namespace std;

int main()
{
    unordered_map<string,double> coll { { "tim", 9.9 },
                                         { "struppi", 11.77 }
                                       };

    // square the value of each element:
    for (pair<const string,double>& elem : coll) {
        elem.second *= elem.second;
    }

    // print each element (key and value):
    for (const auto& elem : coll) {
        cout << elem.first << ": " << elem.second << endl;
    }
}
```

After the usual includes for maps, strings, and iostreams, an unordered map is declared and initialized by two elements. Here, we used nested initializer lists so that

```
{ "tim", 9.9 }
```

and

```
{ "struppi", 11.77 }
```

are the two elements used to initialize the map.

Next, we square the value of each element:

```
for (pair<const string,double>& elem : coll) {
    elem.second *= elem.second;
}
```

Here again, you can see the internal type of the elements, which is a pair<> (see Section 5.1.1, page 60) of constant strings and doubles. Thus, we could not modify the key member first in the element:

```
for (pair<const string,double>& elem : coll) {
    elem.first = ...; //ERROR: keys of a map are constant
}
```

As usual since C++11, we don't have to specify the type of the elements explicitly, because in a range-based for loop, it is deduced from the container. For this reason, the second loop, which outputs all elements, uses auto. In fact, by declaring elem as const auto&, we avoid having copies created:

```
for (const auto& elem : coll) {
    cout << elem.first << " : " << elem.second << endl;
}
```

As a result, one possible output of the program is as follows:

```
struppi: 138.533
tim: 98.01
```

This order is not guaranteed, because the actual order is undefined. If we used an ordinary map instead, the order of the elements would be guaranteed to print the element with key "struppi" before the element with key "tim", because the map sorts the elements according to the key, and the string "struppi" is less than "tim". See Section 7.8.5, page 345, for a corresponding example using a map and also using algorithms and lambdas instead of range-based for loops.

## Other Examples for Unordered Containers

The classes for unordered containers provide a couple of additional optional template arguments, such as the hash function and the equivalence comparison. A default hash function is provided for fundamental types and strings, but we would have to declare our own hash function for other types. This is discussed in Section 7.9.2, page 363.

The next section gives an example of using a map as a so-called associative array. Section 7.9 discusses unordered containers in detail, with additional examples. Unordered multimaps can also be used as dictionaries (see Section 7.9.7, page 383, for an example).

## 6.2.4 Associative Arrays

Both maps and unordered maps are collections of key/value pairs with unique keys. Such a collection can also be thought of as an associative array, an array whose index is not an integer value. As a consequence, both containers provide the subscript operator [].

Consider the following example:

```
// stl/assarray1.cpp

#include <unordered_map>
#include <string>
#include <iostream>
using namespace std;

int main()
{
    // type of the container:
    // - unordered_map: elements are key/value pairs
    // - string: keys have type string
    // - float: values have type float
    unordered_map<string,float> coll;

// insert some elements into the collection
// - using the syntax of an associative array
coll["VAT1"] = 0.16;
coll["VAT2"] = 0.07;
coll["Pi"] = 3.1415;
coll["an arbitrary number"] = 4983.223;
coll["Null"] = 0;

// change value
coll["VAT1"] += 0.03;

// print difference of VAT values
cout << "VAT difference: " << coll["VAT1"] - coll["VAT2"] << endl;
}
```

The declaration of the container type must specify both the type of the key and the type of the value:
`unordered_map<string,float> coll;`
This means that the keys are strings and the associated values are floating-point values.
According to the concept of associative arrays, you can access elements by using the subscript operator `[]`. Note, however, that the subscript operator does not behave like the usual subscript operator for arrays: Not having an element for an index is not an error. A new index (or key) is taken as a reason to create and insert a new map element that has the index as the key. Thus, you can't have an invalid index.

Therefore, in this example, the statement
`coll["VAT1"] = 0.16;`
creates a new element, which has the key "VAT1" and the value `0.16`.
In fact, the following expression creates a new element that has the key "VAT1" and is initialized with its default value (using the default constructor or 0 for fundamental data types):
`coll["VAT1"]`
The whole expression yields access to the value of this new element, so the assignment operator assigns `0.16` then.
Since C++11, you can, alternatively, use `at()` to access values of elements while passing the key. In this case, a key not found results in an `out_of_range` exception:
`coll.at("VAT1") = 0.16;` `// out_of_range exception if no element found`

With expressions such as
`coll["VAT1"] += 0.03;`
or
`coll["VAT1"] - coll["VAT2"]`
you gain read and write access to the value of these elements. Thus, the output of the program is as follows:
`VAT difference: 0.12`
