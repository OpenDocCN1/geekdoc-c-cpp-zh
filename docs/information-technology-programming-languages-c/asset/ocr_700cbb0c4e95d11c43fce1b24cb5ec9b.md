```
```cpp
fputs("strncmp("\abc\0d", "\abc", "\4") == 0: %\n", s);
#include "vers2.h"        (after macro replacement, before file access)
"hello";
"hello, world"
```
```

Space around the # and ## tokens in the macro definition is optional. — end example]

+   7 [Example: To illustrate the rules for placemarker preprocessing tokens, the sequence
+   ```cpp
+   #define f(x,y,z) x # y # z
+   int j[] = { t(1,2,3), t(4,5), t(6,7), t(8,9),
+               t(10,..), t(,11), t(,12), t(,..) };
+   ```
+   results in
+   ```cpp
+   int j[] = { 123, 45, 67, 89,
+               10, 11, 12, };
+   ```
+   — end example]

+   8 [Example: To demonstrate the redefinition rules, the following sequence is valid.
+   ```cpp
+   #define OBJ_LIKE    (1-1)
+   #define OBJ_LIKE    /* white space */ (1-1) /* other */
+   #define FUNC_LIKE(a) ( a )
+   #define FUNC_LIKE(a ) ( /* note the white space */ \
+                           a /* other stuff on this line
+                           */ )
+   ```
+   But the following redefinitions are invalid:
+   ```cpp
+   #define OBJ_LIKE    (0)     // different token sequence
+   #define OBJ_LIKE    (1 - 1) // different white space
+   #define FUNC_LIKE(b) ( a )  // different parameter usage
+   #define FUNC_LIKE(b) ( b )  // different parameter spelling
+   ```
+   — end example]

+   9 [Example: Finally, to show the variable argument list macro facilities:
+   ```cpp
+   #define debug(...) fprintf(stderr, __VA_ARGS__)
+   #define showlist(...) puts(__VA_ARGS__)
+   #define report(test, ...) ((test) ? puts(#test) : printf(__VA_ARGS__))
+   debug("Flag");
+   debug("X = %d\n", x);
+   showlist("The first, second, and third items.");
+   putchar('>'); putchar('>'); putchar('>');
+   ```
+   results in
+   ```cpp
+   fprintf(stderr, "Flag");
+   fprintf(stderr, "X = %d\n", x);
+   puts("The first, second, and third items.");
+   (>>>) puts("x is %d but y is %d", x, y));
+   ```
+   — end example]

# 19.4 Line control

+   1 The string literal of a #line directive, if present, shall be a character string literal.

+   2 The line number of the current source line is one greater than the number of new-line characters read or introduced in translation phase 1 (5.2) while processing the source file to the current token.

+   3 A preprocessing directive of the form