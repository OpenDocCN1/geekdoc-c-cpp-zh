This example demonstrates instantiation and produces no output. Focus on `main()` in Lines 12 through 39. The simplest map and multimap of an integer key to a string value can be seen in Lines 17 and 18. Lines 25 through 28 demonstrate the creation of a map or a multimap initialized to a range of values from another as input. Lines 31 through 36 demonstrate how to instantiate a map or a multimap with your own custom sort criterion. Note that the default sort (in the previous instantiations) uses `std::less<>`, which sorts elements in the increasing order. If you want to change this behavior, you supply a predicate that is a `class` or a `struct` that implements `operator()`. Such a predicate, `struct ReverseSort`, is in Lines 3 through 10 and has been used in the instantiation of a map in Line 32 and a multimap in Line 35.

# Inserting Elements in an STL Map or Multimap

Most functions work in multimap much the same way they work in a map. They accept similar parameters and return similar value types. You can insert elements in both kinds of containers by using the `insert` member function:

```
std::map<int, std::string> mapIntToStr;
// insert pair of key and value using make_pair function
mapIntToStr.insert(make_pair(-1, "Minus One"));
```

As these two containers maintain elements in key-value pairs, you can also directly supply a `std::pair` initialized to the key and value to be inserted:

```
mapIntToStr.insert(pair<int, string>(1000, "One Thousand"));
```

Alternatively, you can use array-like syntax to insert, which does appear quite user friendly and is supported via the subscript operator ([]):

```
mapIntToStr[1000000] = "One Million";
```

You can also instantiate a multimap as a copy of a map:

```
std::multimap<int, std::string> mmapIntToStr(mapIntToStr.begin(),
mapIntToStr.cend());
```

Listing 20.2 demonstrates the various map and multimap instantiation methods.

# Input

# Listing 20.2 Inserting Elements in map and multimap Containers Using Overloads of insert() and Array Semantics via the [] Operator

```
0: #include <map>
1: #include <iostream>
2: #include <string>
3:
4: using namespace std;
5:
6: // Type-define the map and multimap definition for easy readability
```