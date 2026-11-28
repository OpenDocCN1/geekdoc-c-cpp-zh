strings can now be declared as string objects in most cases, there are still times when only C-strings will work. You will be introduced to some of these cases later in the book.

# Assigning a Value to a C-String

The first way in which using a C-string differs from using a string object is that, except for initializing it at the time of its definition, it cannot be assigned a value using the assignment operator. In Program 3-26 we could not, for example, replace the cin statement with the following line of code.

```
name = "Sebastian";			// Wrong!
```

Instead, to assign a value to a C-string, we must use a function called strcpy (pronounced string copy) to copy the contents of one string into another. In the following line of code Cstring is the name of the variable receiving the value, and value is either a string literal or the name of another C-string variable.

```
strcpy(Cstring, value);
```

Program 3-27 shows how the strcpy function works.

# Program 3-27

```
// This program uses the strcpy function to copy one C-string to another.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 12;
   char name1[SIZE],
         name2[SIZE];

   strcpy(name1, "Sebastian");
   cout << "name1 now holds the string " << name1 << endl;

   strcpy(name2, name1);
   cout << "name2 now also holds the string " << name2 << endl;
   return 0;
}
```

# Program Output

name1 now holds the string Sebastian
name2 now also holds the string Sebastian

# Keeping Track of a How Much a C-String Can Hold

Another crucial way in which using a C-string differs from using a string object involves the memory allocated for it. With a string object, you do not have to worry about there being too little memory to hold a string you wish to place in it. If the storage space allocated to the string object is too small, the string class functions will make sure more memory is allocated to it. With C-strings this is not the case. The number of memory cells set aside to hold a C-string remains whatever size you originally set it to in the definition statement. It is the job of the programmer to ensure that the number of characters placed in it does not exceed the