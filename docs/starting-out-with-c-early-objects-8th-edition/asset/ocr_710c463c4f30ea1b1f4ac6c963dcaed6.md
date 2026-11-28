# Program 12-18

```
// This program prints its environment variables.
#include <iostream>
using namespace std;

int main(int argc, char** argv)
{
    extern char **environ; // Needed to access the environment
    int k = 0;
    while(environ[k] != 0) // Is it last C-string in environment?
    {
        // Print the string
        cout << environ[k] << "\n";
        k++;
    }
    return 0;
}
```

The output from this program will vary depending on the user running the program and the machine on which the program is running. It will be similar to what is shown at the beginning of this section.

# Review Questions and Exercises

# Fill-in-the-Blank

+   1. A(n) ______ is represented in memory as an array of characters with a null terminator.
+   2. The ______ statement is required before the C-string library functions can be used in a program.
+   3. A(n) ______ is written in your program as a sequence of characters surrounded by double quotes.
+   4. The type ______ is used by the compiler as the type of a string literal.
+   5. The ______ is used to mark the end of a C-string.
+   6. The ______ class can be used to read input from an in-memory string object.
+   7. The ______ class can be used to write output to an in-memory string object.
+   8. The ______ function returns the length of a string.
+   9. To ______ two strings means to append one string to the other.
+   10. The ______ function concatenates two strings.
+   11. The ______ function copies one string to another.
+   12. The ______ function searches for a string inside of another one.
+   13. The ______ function compares two strings.