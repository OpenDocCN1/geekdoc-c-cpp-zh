This program produces the following output:

```
ID: 1001 Name: Arthur Dent Age: 35
ID: 1002 Name: Mary Poppins Age: 55
ID: 1003 Name: David Copperfield Age: 34
ID: 1004 Name: James Bond Age: 44
ID: 1005 Name: Harry Potter Age: 15
ID: 1006 Name: Bertie Wooster Age: 28
```

# How It Works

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