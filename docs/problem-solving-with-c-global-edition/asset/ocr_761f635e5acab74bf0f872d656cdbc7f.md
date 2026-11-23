For now you can view the first few lines as a funny way to say “this is the beginning of the program.” But we can explain them in a bit more detail. The first line

```
#include <iostream>
```

is called an include directive. It tells the compiler where to find information about certain items that are used in your program. In this case iostream is the name of a library that contains the definitions of the routines that handle input from the keyboard and output to the screen; iostream is a file that contains some basic information about this library. The linker program that we discussed earlier in this chapter combines the object code for the library iostream and the object code for the program you write. For the library iostream this will probably happen automatically on your system. You will eventually use other libraries as well, and when you use them, they will have to be named in directives at the start of your program. For other libraries, you may need to do more than just place an include directive in your program, but in order to use any library in your program, you will always need to at least place an include directive for that library in your program. Directives always begin with the symbol #. Some compilers require that directives have no spaces around the #, so it is always safest to place the # at the very start of the line and not include any space between the # and the word include.

The following line further explains the include directive that we just explained.

```
using namespace std;
```

This line says that the names defined in iostream are to be interpreted in the “standard way” (std is an abbreviation of standard). We will have more to say about this line a bit later in this book.

The third and fourth nonblank lines, shown next, simply say that the main part of the program starts here:

```
int main() {
}
```

The correct term is main function, rather than main part, but the reason for that subtlety will not concern us until Chapter 4. The braces { and } mark the beginning and end of the main part of the program. They need not be on a line by themselves, but that is the way to make them easy to find and we will therefore always place each of them on a line by itself.

The next-to-last line

```
return 0;
```

says to “end the program when you get to here.” This line need not be the last thing in the program, but in a very simple program it makes no sense to place it anywhere else. Some compilers will allow you to omit this line and will figure out that the program ends when there are no more statements to