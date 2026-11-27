# Initializing with Strings

When initializing a character array with a string, simply enclose the string in quotation marks, as shown here:

```
char name[7] = "Warren";
```

Although there are six characters in the string “Warren,” the array must have enough elements to also accommodate the null terminator at the end of the string. It’s important to note that anytime a string literal is used in C++, the null terminator is automatically included. That’s why name is defined above with seven elements. Figure 7-12 shows the contents of name after the initialization:

![](bbox=[0.12, 0.285, 0.88, 0.435])

> NOTE: Recall from Chapter 2 that ‘\0’ represents the null terminator. ‘\0’ is an escape sequence that is stored in memory as a single character. Its ASCII code is 0.

The null terminator is not automatically included when an array is initialized with individual characters. It must be included in the initialization list, as shown below:

```
char name[7] = {'W', 'a', 'r', 'r', 'e', 'n', '\0'};
```

Program 7-9 shows two character arrays initialized with strings. The first is initialized with a string literal and the second is initialized with individual characters.

```
Program 7-9

1 // This program displays the contents of two char arrays.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7   char name1[] = "Holly";
8   char name2[] = {'W', 'a', 'r', 'r', 'e', 'n', '\0'};
9
10  cout << name1 << endl;
11  cout << name2 << endl;
12
13  return 0;
}
```

# Program Output

Holly
Warren