# 12.2 C++ Classes

In previous chapters, we have treated data values as passive quantities to be acted upon by functions. That is, we have passed values to and from functions as arguments, and our functions performed some operation. We took the same approach even when we defined new data types. For example, in Chapter 10, we viewed a student record as passive data, and we implemented operations on the data type as functions to which we passed a record. Similarly, in Chapter 11, we treated an array as a passive quantity, passing it to functions to be processed. (See FIGURE 12.1.)

This separation of operations and data does not correspond very well with the notion of an abstract data type. After all, an ADT consists of both data values and operations on those values. It is preferable to view an ADT as defining an active data structure—one that contains both data and operations within

> Class: A data type in a programming language that is used to represent an abstract data type.

![](bbox=[0.245, 0.375, 0.64, 0.645])

FIGURE 12.1 Data and Operations as Separate Entities

![](bbox=[0.33, 0.705, 0.57, 0.895])

FIGURE 12.2 Data and Operations Bound into a Single Unit