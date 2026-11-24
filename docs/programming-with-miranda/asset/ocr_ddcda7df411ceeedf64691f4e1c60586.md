behaviour of show. Similarly if it is not of the correct type then again it will not effect show, though in this case the compiler will print a warning message.

# Exercise 7.4

Provide a show function for the sequence abstract type.

# Exercise 7.5

Assuming that the underlying type for an abstract date type is a three number tuple (day, month, year), provide functions to display the day and month in US format (month, day), UK format (day, month) and to display the month as a string, such as "Jan" or "Feb".

# 7.3 Further examples of abstract types

This section now presents two more examples of the use of abstract types. The first example collects together the functions over a binary tree and presents an elegant method for providing a generic package for trees. The second, larger, example shows how an array data structure might be implemented in more than one way without affecting the way it is used in existing programs.

# 7.3.1 Trees as abstract types—generic packaging

The major disadvantage of defining a polymorphic search tree is that the ordering function must always be passed as an explicit parameter to the interface functions for tree modification and manipulation. This difficulty can be overcome by incorporating the ordering function into the data structure definition; thus, it is only necessary to specify the ordering function when a tree is first created and thereafter all other interface functions can find the ordering function by inspecting the data structure. The advantage of using an abstype in this situation is that, once the tree has been established, the user of the interface functions need not be aware of the embedded ordering function.