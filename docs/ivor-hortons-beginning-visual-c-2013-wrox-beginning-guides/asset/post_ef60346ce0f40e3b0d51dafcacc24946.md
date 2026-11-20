
for (const auto& r : personnel)
{
  std::cout << std::setw(10) << std::get<ID>(r)
            << std::setw(10) << std::get<firstname>(r)
            << std::setw(10) << std::get<secondname>(r)
            << std::setw(10) << std::get<age>(r) << std::endl;
}

Let's put some of the fragments together into something you can compile and run.

## TRY IT OUT Storing Tuples in an Array

Here's the code for the example:

```
// Ex10_11.cpp Using an array storing tuple objects
#include <array>
#include <tuple>
#include <string>
#include <iostream>
#include <iomanip>
#include <cstring>

const size_t maxRecords{ 100 };
using Record = std::tuple<int, std::string, std::string, int>;
using Records = std::array<Record, maxRecords>;

// Lists the contents of a Records array
void listRecords(const Records& people)
{
  const size_t ID{}, firstname{ 1 }, secondname{ 2 }, age{ 3 };
  std::cout << std::setiosflags(std::ios::left);
  Record empty;
  for (const auto& record : people)
  {
    if (record == empty) break; // In case array is not full
    std::cout << "ID: " << std::setw(6) << std::get<ID>(record)
              << "Name: " << std::setw(25)
              << (std::get<firstname>(record) + " " + std::get<secondname>(record))
              << "Age: " << std::setw(5) << std::get<age>(record) << std::endl;
  }
}

int main()
{
  Records personnel { Record {1001, "Arthur", "Dent", 35},
                      Record {1002, "Mary", "Poppins", 55},
                      Record {1003, "David", "Copperfield", 34},
                      Record {1004, "James", "Bond", 44} };
  personnel[4] = std::make_tuple(1005, "Harry", "Potter", 15);
  personnel.at(5) = Record {1006, "Bertie", "Wooster", 28};

  listRecords(personnel);
}
```

This program produces the following output:

```
ID: 1001 Name: Arthur Dent Age: 35
ID: 1002 Name: Mary Poppins Age: 55
ID: 1003 Name: David Copperfield Age: 34
ID: 1004 Name: James Bond Age: 44
ID: 1005 Name: Harry Potter Age: 15
ID: 1006 Name: Bertie Wooster Age: 28
```

## How It Works

To make the code easier to read, there are two aliases defined:

```
using Record = std::tuple<int, std::string, std::string, int>;
using Records = std::array<Record, maxRecords>;
```

The first defines Record as equivalent to the tuple<> type that stores four fields of type int, string, string, and int. The second defines Records as an array<> type, storing maxRecords elements of type Record. maxRecords is defined as a const of type size_t. Aliases are a great help in simplifying code that uses the STL.

The listRecords() function outputs the elements in a Records array. The first statement in the function body defines constants for accessing the fields in a Record tuple. This enables meaningful names to be used, rather than numeric index values whose meaning would not be obvious. The next statement ensures that subsequent output to the output stream will be left-aligned. The range-based for loop runs through the elements in the Records array that has been passed to the function until an element that is the equivalent of zero is found. Elements that were not explicitly initialized will have been initialized using the no-arg constructor for the element type, Record. Fields in the tuple that each array element contains are accessed with the get<>() function using the constants that were defined for that purpose. The setw() manipulators set the width of the output field for the next item that is written to cout.

In main() you create the personnel array as type Records and initialize the first four elements with Record objects:

```
Records personnel { Record {1001, "Arthur", "Dent", 35},
                      Record {1002, "Mary", "Poppins", 55},
                      Record {1003, "David", "Copperfield", 34},
                      Record {1004, "James", "Bond", 44} };
```

This is clearly a much more readable statement because of the aliases for Records and Record.

The next statement adds another Record to the array:

```
personnel[4] = std::make_tuple(1005, "Harry", "Potter", 15);
```

This uses the operator [] function overload for the personnel array to access the element, and uses the make_tuple() function to create a tuple that is similar to the tuple of type record to be stored in the array.

Curiously, the next statement uses a different technique to set the value for an array element:

```
personnel.at(5) = Record {1006, "Bertie", "Wooster", 28};
```

This uses the at() function for the array, and the argument value of 5 selects the sixth element in the array. Here, the tuple is created using the Record type name. Finally, you call listRecords() to list the contents of personnel. The output shows that everything works as it should.

## ASSOCIATIVE CONTAINERS

I'll just discuss some of those available to give you an idea of how they work. The most significant feature of an associative container such as map<K,T> is that you can retrieve a particular object without searching. The location of an object of type T is determined from a key of type K that you supply along with the object when you add it to the container. You can retrieve any object rapidly just by supplying its key.

For set<T> and multiset<T> containers, objects act as their own keys. You might be wondering what the use of a container is, if before you can retrieve an object, you have to have the object available. After all, if you already have the object, why would you need to retrieve it? The point of set and multiset containers is not so much to store objects for later retrieval, but to create an aggregation of objects that you can test to see whether or not a given object is already a member.

I'll concentrate on map containers. The set and multiset containers are used somewhat less frequently, and their operations are very similar so you should have little difficulty using these after you have learned how to apply map containers.

## Using Map Containers

When you create a map<K, T> container, K is the type of key you use to store an object of type T. Key/object pairs are stored as objects of type pair<K,T> that is defined in the utility header. The utility header is included into the map header so this type definition is automatically available. Here's an example of creating a map:

```
std::map<Person, std::string> phonebook;
```

This defines an empty map container that stores entries that are key/object pairs, with keys of type Person and objects of type string.

> NOTE Although you use class objects here for both keys and objects in the map, the keys and objects can also be fundamental types such as int, or double, or char.

You can also create a map that is initialized with a sequence of pair<K,T> objects from another container:

```
std::map<Person, std::string> phonebook {iter1, iter2};
```

iter1 and iter2 are a pair of iterators defining a series of key/object pairs from another container in the usual way, with iter2 specifying a position one past the last pair to be included in the sequence. These iterators can be input iterators although the iterators you obtain from a map are bidirectional. You obtain iterators to access the contents of a map using the begin() and end() functions, just as you would for a sequence container.

The entries in a map are ordered based on a function object of type less<key> by default, so they will be stored in ascending key sequence. You can change the type function object used for ordering entries by supplying a third template type parameter. For example:

```
std::map<Person, std::string, std::greater<>> phonebook;
```

This map stores entries that are Person/string pairs, where Person is the key with an associated string object. The ordering of entries will be determined by a function object of type greater<>, so the entries will be in descending key sequence.

## Storing Objects

You can define a pair object like this:

```
auto entry = std::pair<Person, std::string>
{Person ("Mel", "Gibson"), "213 345 5678"};
```

This creates the variable entry of type pair<Person, string> and initializes it to an object created from a Person object and a string object. I'm representing a phone number in a very simplistic way, just as a string, but of course it could be a class object identifying the components of the number, such as country code and area code. The Person class is the class from the previous example.

The pair<K, T> class template defines two constructors, a default constructor that creates an object from the default constructors for types K and T, and a constructor that defines an object from a key and its associated object. There are also constructor templates for copy constructors and constructors creating an object from rvalue references.

You can access the elements in a pair through the members first and second; thus, in the example, entry.first references the Person object and entry.second references the string object.

There is a helper template function, make_pair(), defined in the utility header that creates a pair object:

```
auto entry = std::make_pair(Person("Nell", "Gwynne"), "213 345 5678");
```

The make_pair() function automatically deduces the type for the pair, from the argument types. Note that in this case it will be a pair<Person, const char*> object but that will be converted to pair<Person, string> when you insert it into the phonebook map.

All of the comparison operators are overloaded for pair objects, so you can compare them with any of the operators <, <=, ==, !=, >=, and >.

It's often convenient to define an alias to abbreviate the pair<K, T> type you are using. For example:

```
using Entry = std::pair<Person, std::string>;
```

This defines Entry as the alias for the key/object pair type. Having defined Entry, you can use it to create objects. For example:

```
Entry entry1{ Person ("Jack", "Jones"), "213 567 1234"};
```

This statement defines a pair of type pair<Person, string>, using Person ("Jack", "Jones") as the Person argument and "213 567 1234" as the string argument.

You can insert one or more pairs in a map using the insert() function. For example, here's how you insert a single object:

```
phonebook.insert(entry1);
```

This inserts the entry1 pair into the phonebook container, as long as there is no other entry in the map that uses the same key. This version of the insert() function returns a value that is also a pair,
