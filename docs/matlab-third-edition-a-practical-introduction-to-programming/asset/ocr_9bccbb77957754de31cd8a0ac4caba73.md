Note that the entire data structure, cyls, is passed to the function. The function loops through every element, each of which is a structure. It prints the code field for each, which is given by cyls(i).code. To calculate the volume of each cylinder, only the radius and height are needed, so rather than passing the entire structure to the subfunction cylvol (which would be cyls(i)), only the dimensions field is passed (cyls(i).dimensions). The function then receives the dimensions structure as an input argument, and uses the dot operator to refer to the rad and height fields within it.

# PRACTICE 8.5

Modify the function cylvol to calculate the surface area of the cylinder in addition to the volume (2 pi r^2 + 2 pi r h).

# Explore Other Interesting Features

+   Explore the built-in functions cell2struct, which converts a cell array into a vector of structs, and struct2cell, which converts a struct to a cell array.

+   Find the functions that convert from cell arrays to number arrays and vice versa.

+   Explore the orderfields function.

+   Cell arrays and vectors of structures are the main data structures that are typically used in MATLAB. However, MATLAB supports object-oriented programming; as a result, it has built-in classes and allows you to create your own classes. Using classes, you can create other types of data structures (such as linked lists). Some of the terminology and ideas (including objects, handles, and call-back functions) will be introduced in later chapters in this book in the context of more sophisticated plotting techniques and programming graphical user interfaces. For example, there is a class in MATLAB named Map. Using it, you can create your own Map objects, which essentially give you an alternate way of indexing into an array (e.g., you can use strings instead of indices 1,2,3, etc.).

+   Explore the functions deal (which assigns values to variables) and orderfields, which puts structure fields in alphabetical order.

# Summary

# Common Pitfalls

+   Confusing the use of parentheses (cell indexing) versus curly braces (content indexing) for a cell array.