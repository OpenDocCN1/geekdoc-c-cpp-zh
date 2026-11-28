indicates that the function takes two C-strings as parameters (recall that char * is the type of C-string) and returns an integer result. The value of the result is set according to the following convention:

+   • The result is zero if the two strings are equal on a character-by-character basis.
+   • The result is negative if string1 comes before string2 in alphabetical order.
+   • The result is positive if string1 comes after string2 in alphabetical order.

Here is an example of the use of strcmp to determine if two strings are equal:

```
if (strcmp(string1, string2) == 0)
    cout << "The strings are equal";
else
    cout << "The strings are not equal";
```

Program 12-4, which incorrectly tested two C-strings with a relational operator, can be correctly rewritten with the strcmp function, as shown in Program 12-5.

# Program 12-5

```
1 // This program correctly tests two C-strings for
2 // equality with the strcmp function.
3 #include <iostream>
4 #include <cstring>
5 using namespace std;
6
7 int main()
8 {
9 // Two arrays for two strings
10 const int LENGTH = 40;
11 char firstString[LENGTH], secondString[LENGTH];
12
13 // Read two strings
14 cout << "Enter a string: ";
15 cin.getline(firstString, LENGTH);
16 cout << "Enter another string: ";
17 cin.getline(secondString, LENGTH);
18
19 // Compare the strings for equality with strcmp
20 if (strcmp(firstString, secondString) == 0)
21 cout << "You entered the same string twice.\n";
22 else
23 cout << "The strings are not the same.\n";
24
25 return 0;
26 }
```

# Program Output with Example Input Shown in Bold

```
Enter a string: **Alfonso**[Enter]
Enter another string: **Alfonso**[Enter]
You entered the same string twice.
```

The function strcmp is case sensitive when it compares strings. If the user enters “Dog” and “dog” in Program 12-5, it will report they are not the same. Some compilers