# '\n' and "\n"

'\n' and "\n" sometimes seem like the same thing. In a cout statement, they produce the same effect, but they cannot be used interchangeably in all situations. '\n' is a value of type char and can be stored in a variable of type char. On the other hand, "\n" is a string that happens to be made up of exactly one character. Thus, "\n" is not of type char and cannot be stored in a variable of type char.

The member function put is analogous to the member function get except that it is used for output rather than input. put allows your program to output one character. The member function put takes one argument, which should be an expression of type char, such as a constant or a variable of type char. The value of the argument is output to the stream when the function is called. For example, the following outputs the letter 'a' to the screen.

```
cout.put('a');
```

The function cout.put does not allow you to do anything you could not do by using the methods we discussed previously, but we include it for completeness.

If your program uses cin.get or cout.put, then just as with other uses of cin and cout, your program should include the following directive:

```
#include <iostream>
```

Similarly, if your program uses get for an input-file stream or put for an output-file stream, then just as with any other file I/O, your program should contain the following directive:

```
#include <fstream>
```

# The Member Function put

Every output stream has a member function named put, which takes one argument which should be an expression of type char. When the member function put is called, the value of its argument (called Char_Expression below) is output to the output stream.

# SYNTAX

```
Output_Stream.put(Char_Expression);
```

(continued)