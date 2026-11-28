```
string name;
cout << "Enter your name: ";
cin >> name;
cout << "Hello, " << name << endl;
```

This is, in fact, how strings are normally treated and processed—as single entities. However, C++ provides the ability to index them with a subscript, like an array, so they can be processed character by character. If "Warren" were entered for the name in the previous code segment, it would be stored in the name string object as shown in Figure 8-11.

# Figure 8-11

| 'W' | 'a' | 'r' | 'r' | 'e' | 'n' |
|---|---|---|---|---|---|
| name | name | name | name | name | name |
| [0] | [1] | [2] | [3] | [4] | [5] |

> NOTE: Both string objects and C-strings are stored as characters in contiguous bytes of memory, as shown in Figure 8-11. String literals and C-strings are terminated by placing a '\0', which represents the null terminator, in the byte of memory following the last character of the string. There is no guarantee, however, how string objects will be implemented. Many versions of C++ do terminate string objects with the null terminator, but it is never safe to assume they will be terminated this way.

If we wanted to process the string character by character, like a regular array, we could do so. For example the statement

```
cout << name[0]; would print the letter W,
cout << name[1]; would print the letter a, and so forth
```

Program 8-12 illustrates character by character string processing. It reads in a string and then counts the number of vowels in the string. The string class member function length is used to determine how many characters are in the string.

# Program 8-12

```
1 // This program illustrates how a string can be processed as an array
2 // of individual characters. It reads in a string, then counts the
3 // number of vowels in the string. It uses the toupper function to
4 // uppercase each letter in the string and the string class member
5 // function length() to determine how many characters are in the string.
6 #include <iostream>
7 #include <string> // Needed to use string objects
8 #include <cctype> // Needed for the toupper function
9 using namespace std;
10
11 int main()
12 {
13 char ch;
14 int vowelCount = 0;
15 string sentence;
```