![](bbox=[0.14, 0.06, 0.76, 0.31])

FIGURE 10.2 Atomic (Simple) and Structured Data Types

> Structured data type A data type in which each value is a collection of components and whose organization is characterized by the method used to access its individual components. The structured data types allow access to individual components. The data type include the storage and retrieval of individual components.

In contrast, a structured data type is a type in which each value is a collection of component items. The entire collection is given a single name, yet each component can still be accessed individually.

An example of a structured data type in C++ is the string class, which is used for creating and manipulating strings. When you declare a variable myString to be of type string, myString does not represent just one atomic data value; rather, it represents an entire collection of characters. Even so, each of the components in the string can be accessed individually by using an expression such as myString.at(3), which accesses the char value at position 3.

Simple data types, both built-in and user defined, are the building blocks for structured types. A structured type gathers together a set of component values and usually imposes a specific arrangement on them (see FIGURE 10.2). The method used to access the individual components of a structured type depends on how the components are arranged. As we discuss various ways of structuring data, we will look at the corresponding access mechanisms.

FIGURE 10.3 shows the structured types available in C++. This figure is a portion of the complete diagram presented in Figure 3.1.

The struct and union data types are discussed in this chapter. The array is presented in Chapter 11; the class is the topic of Chapter 12.

![](bbox=[0.25, 0.77, 0.65, 0.92])

FIGURE 10.3 C++ Structured Types