
to the get() function is the tuple that you are accessing. For example, here's how you could list the records in our personnel container:

```cpp
cout << std::setiosflags(std::ios::left); // Left align output
for(auto iter = personnel.begin(); iter != personnel.end(); ++iter)
    cout << std::setw(10) << get<0>(*iter) << std::setw(10) << get<1>(*iter)
    << std::setw(10) << get<2>(*iter) << std::setw(10) << get<3>(*iter)
    << endl;
```

This outputs the fields in each tuple in personnel on a single line, where the fields are left-justified in a field width of 10 characters, so it looks tidy. Note that the type parameter to the get() function template must be a compile-time constant. This implies that you cannot use a loop index variable as the type parameter, so you can't iterate over the fields in a loop. It is helpful to define some integer constants that you can use to identify the fields in a tuple in a more readable way. For example, you could define the following constants:

```cpp
const size_t ID(0), firstname(1), secondname(2), age(3);
```

Now you can use these variables as type parameters in get() function instantiations making it much clearer which field you are retrieving.

Let's put some of the fragments together into something you can compile and run.

## TRY IT OUT Storing tuples in an array

Here's the code for the example:

![](img/285328c3dc38864544b261ce1963585c_740_0.png)

```cpp
// Ex10_0.cpp Using an array storing tuple objects
#include <array>
#include <tuple>
#include <string>
#include <iostream>
#include <iomanip>
#include <istream>

using std::get;
using std::cout;
using std::endl;
using std::setw;
using std::string;

const size_t maxRecords(100);
typedef std::tuple<int, string, string, int> Record;
typedef std::array<Record, maxRecords> Records;

// Lists the contents of a Records array
void listRecords(const Records& people)
{
    const size_t ID(0), firstname(1), secondname(2), age(3);
    cout << std::setiosflags(std::ios::left);
    for(auto iter = people.begin(); iter != people.end(); ++iter)
    {
        if(*iter == Record()) break;
        cout << setw(6) << get<ID>(*iter) << setw(15) << get<firstname>(*iter)
             << setw(15) << get<secondname>(*iter) << setw(5) << get<age>(*iter)
             << endl;
    }
}
int main()
{
   Records personnel = {Record{1001, "Clarke", "Kent", 89},
                        Record{1002, "Mary", "Pickford", 55},
                        Record{1003, "Mel", "Smith", 34},
                        Record{1004, "June", "Whitfield", 74}};
   personnel[4] = std::make_tuple(1005, "Charles", "Chaplin", 42);
   personnel.at(5) = Record{1006, "Lewis", "Hamilton", 22};
   listRecords(personnel);
   return 0;
}
```

code snippet Ex10_10.cpp

This program produces the following output:

1001 Clarke Kent 89
1002 Mary Pickford 55
1003 Mel Smith 34
1004 June Whitfield 74
1005 Charles Chaplin 42
1006 Lewis Hamilton 22

## How It Works

To make the code easier to read, there are two typedef statements:

```cpp
typedef std::tuple<int, string, string, int> Record;
typedef std::array<Record, maxRecords> Records;
```

The first typedef statement defines Record as equivalent to the tuple<> type that stores four fields of type int, string, string, and int. The second typedef defines Records as an array<> type, storing maxRecords elements of type Record. maxRecords is defined as a const value of type size_t. typedef statements are a great help in simplifying code that uses the STL.

The listRecords() function outputs the elements in a Records array:

```cpp
void listRecords(const Records& people)
{
   const size_t ID(0), firstname(1), secondname(2), age(3);
   cout << setiosflags(std::ios::left);
   for(auto iter = people.begin(); iter != people.end(); ++iter)
   {
      if(*iter == Record()) break;
      cout << setw(6) << get<ID>(*iter) << setw(15) << get<firstname>(*iter)
           << setw(15) << get<secondname>(*iter) << setw(5) << get<age>(*iter)
           << endl;
   }
}
```

The first statement in the function body defines constants for accessing the fields in a `Record` tuple. This enables meaningful names to be used, rather than numeric index values whose meaning would not be obvious. The next statement ensures that subsequent output to the standard output stream will be left-aligned. The `for` loop uses an iterator to run through the elements in the `Records` array that has been passed to the function. Elements that were not explicitly initialized will have been initialized using the no-arg constructor for the element type, `Record`. You don't want to see elements that are the equivalent of zero, so the `if` statement ends the loop when such an element is found. Fields in the tuple that each array element contains are accessed with the `get<>()` function using the constants that were defined for that purpose. The `setw()` manipulators set the width of the output field for the next item that is written to `cout`.

In `main()` you create the `personnel` array as type `Records` and initialize the first four elements with `Record` objects:

```cpp
Records personnel = {Record(1001, "Clarke", "Kent", 89),
                       Record(1002, "Mary", "Pickford", 55),
                       Record(1003, "Mel", "Smith", 34),
                       Record(1004, "June", "Whitfield", 74)};
```

This is clearly a much more readable statement because of the `typedef` statements for `Records` and `Record`.

The next statement adds another `Record` to the array:

```cpp
personnel[4] = std::make_tuple(1005, "Charles", "Chaplin", 42);
```

This uses the `operator[]()` function overload for the `personnel` array to access the element, and uses the `make_tuple()` function to create a tuple that is similar to the tuple of type `Record` to be stored in the array.

Curiously, the next statement uses a different technique to set the value for an array element:

```cpp
personnel.at(5) = Record(1006, "Lewis", "Hamilton", 22);
```

This uses the `at()` function for the array, and the argument value of `5` selects the sixth element in the array. Here, the tuple is created using the `Record` type name.

Finally, in `main()`, you call the `listRecords()` function to list the contents of `personnel`. The output shows that everything works as it should.

## ASSOCIATIVE CONTAINERS

The most significant feature of the associative containers such as `map<K, T>` is that you can retrieve a particular object without searching. The location of an object of type `T` within an associative container is determined from a key of type `K` that you supply along with the object, so you can retrieve any object rapidly just by supplying the appropriate key. The key is actually a sort key that determines the order of the entries in the map.

For `set<T>` and `multiset<T>` containers, objects act as their own keys. You might be wondering what the use of a container is if, before you can retrieve an object, you have to have the object available. After all, if you already have the object, why would you need to retrieve it? The point of set and multiset containers is not so much to store objects for later retrieval, but to create an aggregation of objects that you can test to see whether or not a given object is already a member.

In this section, I'll concentrate on map containers. The set and multiset containers are used somewhat less frequently, and their operations are very similar to the map and multiset containers, so you should have little difficulty using these once you have learned how to apply the map containers.

## Using Map Containers

The template for map containers is defined in the <map> header. When you create a map<K, T> container, you must supply type arguments for the type of key you will use, K, and the type of the object associated with a key, T. Here's an example:

```cpp
map<Person, string> phonebook;
```

This defines an empty map container that stores entries that are key/object pairs, where the keys are of type Person and the objects are of type string.

> NOTE Although you use class objects here for both keys and objects to be stored in the map, the keys and associated objects in a map can also be of any fundamental type, such as int, or double or char.

You can also create a map container that is initialized with a sequence of key/object pairs from another map container:

```cpp
map<Person, string> phonebook(iter1, iter2);
```

iter1 and iter2 are a pair of iterators defining a series of key/object pairs from included container in the usual way, with iter2 specifying a position one past the last pair to be included in the sequence. You obtain iterators to access the contents of a map by calling the begin() and end() functions, just as you would for a sequence container. The iterators for a map are bidirectional iterators.

The entries in a map are ordered based on a function object of type less<Key> by default, so they will be stored in ascending key sequence. You can change the type of function object used for ordering entries in a map by supplying a third template type parameter. For example:

```cpp
map<Person, string, greater<Person>> phonebook;
```

This map stores entries that are Person/string pairs, where Person is the key with an associated string object. The ordering of entries will be determined by a function object of type greater<Person>, so the entries will be in descending key sequence.
