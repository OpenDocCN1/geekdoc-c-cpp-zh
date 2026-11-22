```
return 0;
}
```

**Input-Output:**
Enter five names
Harshith
Nishchith
Darshan
Prashanth
Pooja

List of Names
Harshith
Nishchith
Darshan
Prashanth
Pooja

# Explanation

In Program 9.15, `names` is declared to be two-dimensional array of `char` type of size 5*20. At maximum, it can accommodate five names and no. of characters in each name can be up to 20 characters. The following segment of the program:

```
for ( i = 0; i < 5; i++)
cin >> names[i];
```

is to accept five names into the 2-d array. Within the loop, when `i` takes 0, the first string is read into `names[0]`, when `i` takes 1, the second string is read into `names [1]` and so on.
Similarly, the segment:

```
for ( i = 0; i < 5; i++)
cout << names[i] << "\n";
```

displays all the five names on the standard output.

# 9.6.1 Initialization of a 2-d Array of char Type

Just as we initialize arrays of two-dimensions of numeric type, we can even think of initializing two-dimensional arrays of `char` type. We know that a two-dimensional array of `char` type is used to store a collection of strings. The initializer-list contains string constants separated by commas and the number of string constants should not exceed the size specified within the first pair of square brackets.

Note that the size within the second pair of square brackets is a must and the size within the first pair of square brackets is optional.

# Program 9.16 To Illustrate Initialization of Strings

```
#include <iostream.h>
int main(void)
{
char names[5][10] = { "Raghav", "Nishu", "Harshith", "Asha", "Veena" };
```