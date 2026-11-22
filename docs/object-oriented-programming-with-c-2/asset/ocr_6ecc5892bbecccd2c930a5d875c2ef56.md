# 11.5.1 Array of Pointers to Strings

We now know that a pointer variable to char type can represent a string. If we are to deal with more than one string, then we can use an array of pointers to char type to represent the strings. An example of the declaration of an array of pointers to char type is:

```
char *ptr[10];
```

Here, ptr[0], ptr[1],..., ptr[9] are all pointers to char type and each of them can denote a string.

# Program 11.8 To Illustrate Array of Pointers to Strings

```
#include <iostream.h>

int main(void)
{
 char *names[5] = ( "Nishu", "Harsha", "Shobha", "Devaraj", "Asha" );
 int i;

 cout << "The list of five Names \n";
 for(i = 0; i < 5; i++)
 cout << names[i] << "\n"; .

 return 0;
}
```

# Input-Output:

The list of five Names
Nisha
Harsha
Shobha
Devaraj
Asha

# Explanation

In Program 11.8, names is declared to be an array of pointers to char type and of size 5. The array of pointers is initialized with five strings. names [0] denotes the string “Nisha”; names [1] denotes the string “Harsha”, and so on. i is declared to be a variable of int type. It is to select each string in the list of strings. A for loop is used to display the strings represented by the pointers of the array names.

# Program 11.9 To Sort a List of Names Using Array of Pointers to Strings

```
#include <iostream.h>
#include <string.h>

int main(void)
{
 char *t, *names[5] = ( "Nishu", "Harsha", "Shobha", "Devaraj", "Pooja" );
 int i, j;
```