13.18 TRUE or FALSE: Constructors are never declared with a return data type.

13.19 TRUE or FALSE: Destructors are never declared with a return type.

13.20 TRUE or FALSE: Destructors may take any number of arguments.

# 13.10 Overloading Constructors

# CONCEPT: A class can have more than one constructor.

Recall from Chapter 6 that when two or more functions share the same name, the function is said to be overloaded. Multiple functions with the same name may exist in a C++ program, as long as their parameter lists are different.

A class's member functions may be overloaded, including the constructor. One constructor might take an integer argument, for example, while another constructor takes a double. There could even be a third constructor taking two integers. As long as each constructor takes a different list of parameters, the compiler can tell them apart. For example, the string class has several overloaded constructors. The following statement creates a string object with no arguments passed to the constructor:

```
string str;
```

This executes the string class's default constructor, which stores an empty string in the object. Another way to create a string object is to pass a string literal as an argument to the constructor, as shown here:

```
string str("Hello");
```

This executes an overloaded constructor, which stores the string "Hello" in the object.

Let's look at an example of how you can create overloaded constructors. The InventoryItem class holds the following data about an item that is stored in inventory:

+   * Item's description (a string object)
+   * Item's cost (a double)
+   * Number of units in inventory (an int)

The following code shows the class. To simplify the code, all the member functions are written inline. (This file is stored in the Student Source Code Folder Chapter 13\InventoryItem)

# Contents of InventoryItem.h

```
1 // This class has overloaded constructors.
2
3 #ifndef INVENTORYITEM_H
4 #define INVENTORYITEM_H
5 #include <string>
6 using namespace std;
7
8 class InventoryItem
```