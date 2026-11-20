Command-line arguments are given after the name of a program and are passed in to the program from the operating system:

```
C:\my_program\my_program.exe arg1 arg2
```

Command line arguments are passed directly into your main function—to use command line arguments, you must provide the full declaration of the main function (previously all the main functions we've seen have had an empty argument list). In fact, main takes two parameters: one parameter is the number of command line arguments, and the other parameter is a full list of all of the command line arguments.

The full declaration of main looks like this:

```
int main (int argc, char *argv[])
```

The integer, argc, is the argument count. It is the number of arguments passed into the program from the command line, including the name of the program. You might wonder why you have not needed to include these arguments in every program; the answer is simply that if you don't put them in, the compiler ignores the fact that they are passed in to the function.

The array of character pointers is the listing of all the arguments. argv[ 0 ] is the name of the program, or an empty string if the name is not available. After that, every element number less than argc is a command line argument. You can use each argv element just like a string. argv[ argc ] is a NULL pointer.

Let's look at an example program that takes a command line argument—in this case, a program that takes the name of a file and outputs the entire text of it onto the screen.

```
#include <fstream>
#include <iostream>
using namespace std;
int main (int argc, char *argv[])
{
    // argc should be 2 for correct execution, the program name
    // and the filename
    if ( argc != 2 )
    {
        // when printing out usage instructions, you can use
        // argv[ 0 ] as the file name
        cout << "usage: " << argv[ 0 ] << " <filename>" << endl;
    }
    else
    {
        // We assume argv[ 1 ] is a filename to open
        ifstream the_file ( argv[ 1 ] );
        // Always check to see if file opening succeeded
        if ( !the_file.is_open() )
        {
            cout << "Could not open file " << argv[ 1 ] << endl;
            return 1;
        }
```