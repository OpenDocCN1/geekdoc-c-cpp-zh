
![](img/bfe1e10d2bf69f8a8d1489d0304183e2_535_0.png)

Figure 20.1 Visual illustration of a container for pairs, each holding a key and a value.

The difference between map and multimap is that the latter allows for duplicates, whereas the former can only store pairs with unique keys.

To facilitate quick searching, STL implementations of map and multimap internally look like binary trees. This means that elements inserted in a map or a multimap are sorted on insertion.

It also means that, unlike in a vector, where an element at a position can be replaced by another, an element in a map at a given position cannot be replaced by a new element of a different value. This is because the map would ideally like to have it placed in a potentially different location, in accordance with its value relative to the elements in the internal tree.

> **Tip**
> 
> To use the class `std::map` or `std::multimap`, include the header:
> 
> ```cpp
> #include <map>
> ```

## Basic std::map and std::multimap Operations

STL map and multimap are template classes that need to be instantiated before you can use any of their member functions.

## Instantiating std::map or std::multimap

Instantiating a map or multimap for an integer as a key and a string as a value requires a specialization of the template class std::map or std::multimap. The template instantiation of the map class needs the programmer to specify the key type, the value type, and optionally a predicate that helps the map class to sort the elements on insertion. Therefore, typical map instantiation syntax looks like this:

```
#include <map>
using namespace std;
...
... <keyType, valueType, Predicate=std::less <keyType>> mapObj;
multimap <keyType, valueType, Predicate=std::less <keyType>> mmapObj;
```

Thus, the third template parameter is optional. When you supply only the key type and the value type and ignore the third template parameter, std::map and std::multimap default to class std::less<> to define the sort criteria. Thus, a map or multimap that maps an integer to a string looks like this:

```
std::map<int, string> mapIntToStr;
std::multimap<int, string> mmapIntToStr;
```

Listing 20.1 illustrates instantiation techniques in greater detail.

## Listing 20.1 Instantiating map and multimap Objects That Map an int Key to a string Value

### Input

```
#include<map>
#include<string>

template<typename KeyType>
struct ReverseSort
{
  bool operator()(const KeyType& key1, const KeyType& key2) const
  {
    return(key1 > key2);
  }
};

int main()
{
  using namespace std;

  // map and multimap key of type int to value of type string
  map<int, string> mapIntToStr1;
  multimap<int, string> mmapIntToStr1;

  // map and multimap constructed as a copy of another
  map<int, string> mapIntToStr2(mapIntToStr1);
  multimap<int, string> mmapIntToStr2(mmapIntToStr1);

  // map and multimap constructed given a part of another map or mult
  map<int, string> mapIntToStr3(mapIntToStr1.cbegin(),
                                mapIntToStr1.cend());

  multimap<int, string> mmapIntToStr3(mmapIntToStr1.cbegin(),
                                      mmapIntToStr1.cend());

  // map and multimap with a predicate that inverses sort order
  map<int, string, ReverseSort<int> > mapIntToStr4
    (mapIntToStr1.cbegin(), mapIntToStr1.cend());

  multimap<int, string, ReverseSort<int> > mmapIntToStr4
    (mapIntToStr1.cbegin(), mapIntToStr1.cend());

  return 0;
}
```

### Output

This code snippet produces no output

### Analysis

This example demonstrates instantiation and produces no output. Focus on `main()` in Lines 12 through 39. The simplest map and multimap of an integer key to a string value can be seen in Lines 17 and 18. Lines 25 through 28 demonstrate the creation of a map or a multimap initialized to a range of values from another as input. Lines 31 through 36 demonstrate how to instantiate a map or a multimap with your own custom sort criterion. Note that the default sort (in the previous instantiations) uses `std::less<>`, which sorts elements in the increasing order. If you want to change this behavior, you supply a predicate that is a `class` or a `struct` that implements `operator()`. Such a predicate, `struct ReverseSort`, is in Lines 3 through 10 and has been used in the instantiation of a map in Line 32 and a multimap in Line 35.

## Inserting Elements in an STL Map or Multimap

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

## Listing 20.2 Inserting Elements in map and multimap Containers Using Overloads of insert() and Array Semantics via the [] Operator

### Input

```
#include <map>
#include <iostream>
#include <string>

using namespace std;

// Type-define the map and multimap definition for easy readability
typedef map <int, string> MAP_INT_STRING;
typedef multimap <int, string> MMAP_INT_STRING;

template <typename T>
void DisplayContents(const T& cont)
{
for(auto element = cont.cbegin();
element != cont.cend();
++element)
cout << element->first << " ->" << element->second << endl;

cout << endl;
}

int main()
{
MAP_INT_STRING mapIntToStr;

// Insert key-value pairs into the map using value_type
mapIntToStr.insert(MAP_INT_STRING::value_type(3, "Three"));

// Insert a pair using function make_pair
mapIntToStr.insert(make_pair(-1, "Minus One"));

// Insert a pair object directly
mapIntToStr.insert(pair<int, string>(1000, "One Thousand"));

// Use an array-like syntax for inserting key-value pairs
mapIntToStr[1000000] = "One Million";

cout << "The map contains " << mapIntToStr.size();
cout << " key-value pairs. They are: " << endl;
DisplayContents(mapIntToStr);

// instantiate a multimap that is a copy of a map
MMAP_INT_STRING mmapIntToStr(mapIntToStr.cbegin(),
mapIntToStr.cend());

// The insert function works the same way for multimap too
// A multimap can store duplicates - insert a duplicate
mmapIntToStr.insert(make_pair(1000, "Thousand"));

cout << endl << "The multimap contains " << mmapIntToStr.size();
cout << " key-value pairs. They are: " << endl;
DisplayContents(mmapIntToStr);

// The multimap can return number of pairs with same key
cout << "The number of pairs in the multimap with 1000 as their key";
cout << mmapIntToStr.count(1000) << endl;
return 0;
}
```

### Output

The map contains 4 key-value pairs. They are:
-1 -> Minus One
3 -> Three
1000 -> One Thousand
1000000 -> One Million

The multimap contains 5 key-value pairs. They are:
-1 -> Minus One
3 -> Three
1000 -> One Thousand
1000 -> Thousand
1000000 -> One Million

The number of pairs in the multimap with 1000 as their key: 2

### Analysis

Note how `typedef` is used with the template instantiation of `map` and `multimap` in Lines 7 and 8. You can do this to make your code look a bit simpler (and reduce clutter caused by template syntax). Lines 10 through 19 are a form of `DisplayContents()` adapted for `map` and `multimap` in which the iterator is used to access first, which indicates the key, and second, which indicates the value. Lines 26 through 32 demonstrate the different ways of inserting a key-value pair into a `map` using overloaded variants of method `insert()`. Line 35 demonstrates how you can use array semantics via the operator `[]` to insert elements in a map. Note that these insert mechanisms work as well as a multimap, as demonstrated in Line 47, where you insert a duplicate into a multimap. Interestingly, the multimap is initialized as a copy of the map, as shown in Lines 42 and 43. The output demonstrates how the two containers have automatically sorted the input key/value pairs in ascending order of keys. The output also demonstrates that the multimap can store two pairs with the same key (in this case 1000). Line 55 demonstrates the use of `multimap::count()` to determine the number of elements with a supplied key in the container.

## Finding Elements in an STL map Container

Associative containers, such as `map` and `multimap`, feature the member function `find()`,
