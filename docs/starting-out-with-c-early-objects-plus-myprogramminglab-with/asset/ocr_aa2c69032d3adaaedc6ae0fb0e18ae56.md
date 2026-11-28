Because an array is a sequence of consecutive memory locations that store values of the same type, a C-string is really a null-terminated array of characters. C-strings can appear in a program in one of three forms:

+   - "Hard-coded" string literals
+   - Programmer-defined arrays of character
+   - Pointers to character

Regardless of which one of the three forms a C-string appears in a program, a C-string is always a null-terminated array of characters and is represented in the program by a pointer to the first character in the array. In other words, the type of a C-string is

```
char *
```

that is, the type of a C-string is pointer to char.

# String Literals

String literals, also called string constants, are written directly into the program as a sequence of characters enclosed in double quotes: For example,

> "What is your name?"
> "Bailey"

are both string literals.

When the compiler encounters a string literal such as "Bailey", it allocates an array of seven characters, stores the six characters of "Bailey" in the first six entries of the array, and then stores the null character in the last entry, as shown in Figure 12-1. The compiler then treats the address of the first character of the array (which has type char *) as the value of the string literal.

# Figure 12-1

| B | a | i | l | e | y | \0 |

Program 12-1 illustrates the fact that a string literal is regarded by the compiler as a value of type const char *. The key word const indicates that the compiler does not expect the programmer to alter the contents of the string literal.

# Program 12-1

```
1 //This program demonstrates that string literals
2 //are pointers to char.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
```