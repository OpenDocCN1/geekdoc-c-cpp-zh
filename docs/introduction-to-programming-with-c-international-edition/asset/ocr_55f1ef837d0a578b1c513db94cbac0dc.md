![](bbox=[0.155, 0.085, 0.185, 0.115])

A string object invokes the append, assign, erase, replace, and insert functions to change the contents of the string object. These functions also return the new string. For example, in the following code, s1 invokes the insert function to insert "C++ and " into s1, and the new string is returned and assigned to s2.

```
```cpp
string s1("Welcome to HTML");
string s2 = s1.insert(11, "C++ and ");
cout << s1 << endl; // s1 becomes Welcome to C++ and HTML
cout << s2 << endl; // s2 becomes Welcome to C++ and HTML
```
```

![](bbox=[0.155, 0.245, 0.185, 0.275])

On most compilers, the capacity is automatically increased to accommodate more characters for the functions append, assign, insert, and replace. If the capacity is fixed and is too small, the function will copy as many characters as possible.

# ## 10.2.10 String Operators

C++ supports operators to simplify string operations. Table 10.1 lists the string operators.

| Operator | Description |
| :--- | :--- |
| [] | Accesses characters using the array subscript operator. |
| = | Copies the contents of one string to the other. |
| + | Concatenates two strings into a new string. |
| += | Appends the contents of one string to the other. |
| << | Inserts a string to a stream |
| >> | Extracts characters from a stream to a string delimited by a whitespace or the null terminator character. |
| ==, !=, <, <=, >, >= | Six relational operators for comparing strings. |

Here are the examples to use these operators:

```
```cpp
string s1 = "ABC"; // The = operator
string s2; // The operator
for (int i = s2.size() - 1; i >= 0; i--)
cout << s2[i]; // The [] operator

string s3 = s1 + "DEF"; // The + operator
cout << s3 << endl; // s3 becomes ABCDEFG

s1 += "ABC";
cout << s1 << endl; // s1 becomes ABCABC

s1 = "ABC";
s2 = "ABC";
cout << (s1 == s2) << endl; // Displays 0 (means false)
cout << (s1 != s2) << endl; // Displays 1 (means true)
cout << (s1 > s2) << endl; // Displays 0 (means false)
cout << (s1 >= s2) << endl; // Displays 0 (means false)
cout << (s1 < s2) << endl; // Displays 1 (means true)
cout << (s1 <= s2) << endl; // Displays 1 (means true)
```
```