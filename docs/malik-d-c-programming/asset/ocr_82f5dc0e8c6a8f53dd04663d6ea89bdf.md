Like any other data type such as `int`, an ADT has three things associated with it: the name of the ADT, called the **type name**; the set of values belonging to the ADT, called the **domain**; and the set of **operations** on the data. (For example, for the data type `int`, the type name is `int`, the domain is the set of integers between -2147483648 and 2147483647 (inclusive), and the operations on `int` type are +, -, *, /, and $.) Following these conventions, we can define the `clockType` ADT as follows:

```
dataTypeName
clockType
domain
Each clockType value is a time of day in the form of hours,
minutes, and seconds.
operations
Set the time.
Return the time.
Print the time.
Increment the time by one second.
Increment the time by one minute.
Increment the time by one hour.
Compare the two times to see whether they are equal.
```

# EXAMPLE 10-7

A list is defined as a set of values of the same type. Because all values in a list are of the same type, a convenient way to represent and process a list is to use an array. You can define a list as an ADT as follows:

```
dataTypeName
listType
domain
Every listType value is an array of, say, 1000 numbers
operations
Check to see whether the list is empty.
Check to see whether the list is full.
Search the list for a given item.
Delete an item from the list.
Insert an item in the list.
Sort the list.
Destroy the list.
Print the list.
```

The next obvious question is how to implement an ADT in a program. To implement an ADT, you must represent the data and write algorithms to perform the operations.

The previously used classes to group data and functions together. Furthermore, our definition of a class consisted only of the specifications of the operations; functions to implement the operations were written separately. Thus, we see that classes are a convenient way to implement an ADT. In fact, in C++, classes were specifically designed to handle ADTs.