# # Pointers to char

As we have seen, C-strings can be represented as string literals or as arrays of characters. Both of these methods allocate an array and then use the address of the array as a pointer to `char` to actually represent the string. The difference between the two is that in the first case, the array used to store the string is allocated implicitly by the compiler, whereas in the second, the array is explicitly allocated by the programmer.

The third method of representing a C-string uses a pointer to `char` to point to a C-string whose storage has already been allocated by one of the other two methods. Here are some examples of using C-strings in this way:

```
```cpp
char name[] = "John Q. Public";
char *p;
p = name;       // Point to an existing C-string
cout << p << endl;  // Print
p = "Jane Doe";   // Point to another C-string
cout << p << endl;  // Print
```
```

A major advantage in using a pointer variable to represent a C-string is the ability to make the pointer point to different C-strings.

Another way to use a pointer to a `char` as a C-string is to define the pointer and then set it to point to dynamically allocated storage returned by the `new` operator. This is illustrated in Program 12-3.

# ## Program 12-3

```
```cpp
// This program illustrates dynamic allocation
// of storage for C-strings.
#include <iostream>
using namespace std;

int main()
{
    const int NAME_LENGTH = 50; // Maximum length
    char *pname;       // Address of array

    // Allocate the array
    pname = new char[NAME_LENGTH];

    // Read a string
    cout << "Enter your name: ";
    cin.getline(pname, NAME_LENGTH);

    // Display the string
    cout << "Hello " << pname;
    return 0;
}
```
```

# ## Program Output with Example Input Shown in Bold

Enter your name: George[Enter]
Hello George