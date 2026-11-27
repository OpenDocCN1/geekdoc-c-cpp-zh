| 2 | 8 | 9 | 7 | | | | 5 | | | 8 | 3 | 7 | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | 3 | 4 | | | | 7 | | | 1 | 9 | 2 | 5 | | |
| 9 | 9 | 0 | | 3 | 4 | 5 | 6 | | | | 1 | 2 | | |
| EOF | | | | | | | | | | | | | | |

# Formatting Using stringstream Objects

In Chapter 11, you learned about the library class stringstream. Objects of that class are capable of writing to strings stored in memory and can be used to format certain types of data. You'll see how to include the appropriate header file in your program before you can use the stringstream class:

```
#include <sstream>
```

Stream objects of stringstream type are defined in the usual way:

```
stringstream ostr;
```

Once a string stream object has been defined, we can write to it using the insertion operator << just as we can write to the console manipulator. The C-string in the string stream can then be extracted using the member function str(). For example, to print onto the screen the string that has been written into the string stream object, we can write

```
cout << ostr.str();
```

Program 13-4 demonstrates the use of a string output stream. It simply writes the squares of the first five positive integers to a string object, then extracts the string and prints it on the screen using cout: