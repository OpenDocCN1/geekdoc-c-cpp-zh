# # Chapter 19
String Handling

# ## 19.1 Introduction

Earlier, we discussed C-strings at length. The C-style strings are character arrays terminated by a special character namely null character '\0'. Even though the C-style strings provide complete control with regard to operations over them, at times, they lead to runtime errors if the presence of the null character at the end of each string is not ensured. Standard C++ provides a built-in class by name string, the objects of which can be used to deal with strings. The standard C++ strings are regarded as a safe alternative to C-strings since there is no direct reliance on the string terminating character '\0'. To be able to use the C++ standard strings, the header file string . h should be included as part of the program.

The string class is provided with constructors, a number of member functions and overloaded operators, which help perform varieties of operations over strings.

The operations include the following of variety:

+   - Creating string objects
+   - Accepting strings from the standard input device, keyboard
+   - Displaying strings on the standard output device, screen
+   - Comparison of two strings
+   - Concatenation of strings
+   - Finding one string in another
+   - Accessing individual characters in a string
+   - Retrieving the length of a string, etc.

# ## 19.2 String Class and Its Constructors

In order to create string objects, the string class provides three constructors. The prototypes of the constructors and their working are given as follows:

+   1. string()