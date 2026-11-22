# STRING LITERALS

Double quotes “” are used to surround string literals or constants. Characters in a string are comparable to character literals in that they are plain characters, escape sequences, and universal characters. We can divide an extensive line into numerous lines using string literals and whitespaces.

Here are some string literal instances. The strings in all three variants are identical.

```
"hello, sweetie"
"hello, \
sweetie"
"hello, " "s" "sweetie"
```

# CONSTANT DEFINITION

In C, there are two straightforward ways to define constants.

+   - Using #define preprocessor
+   - Using const keyword

# #define Preprocessor

The following is the syntax for using the #define preprocessor to declare a constant:

```
#define identifiervalue
```

# Example:

```
#import <Foundation/Foundation.h>
#define LENGTH 10
#define WIDTH 5
#define NEWLINE '\n'
int main() {
   int area;
```