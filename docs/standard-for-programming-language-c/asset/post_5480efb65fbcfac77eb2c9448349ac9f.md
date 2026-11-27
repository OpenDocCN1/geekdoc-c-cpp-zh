
#define mkstr(a) # a
#define in_between(a) mkstr(a)
#define join(c, d) in_between(c ## hash_hash d)
char p[] = join(x, y); // equivalent to char p[] = "x ## y";

The expansion produces, at various stages:

- join(x, y)
- in_between(x ## hash_hash y)
- in_between(x ## y)
- mkstr(x ## y)
- "x ## y"

In other words, expanding hash_hash produces a new token, consisting of two adjacent sharp signs, but this new token is not the ## operator. — end example]

## 16.3.4 Rescanning and further replacement [cpp.rescan]

- 1 After all parameters in the replacement list have been substituted and # and ## processing has taken place, all placemarker preprocessing tokens are removed. Then the resulting preprocessing token sequence is rescanned, along with all subsequent preprocessing tokens of the source file, for more macro names to replace.

- 2 If the name of the macro being replaced is found during this scan of the replacement list (not including the rest of the source file's preprocessing tokens), it is not replaced. Furthermore, if any nested replacements encounter the name of the macro being replaced, it is not replaced. These nonreplaced macro name preprocessing tokens are no longer available for further replacement even if they are later (re)examined in contexts in which that macro name preprocessing token would otherwise have been replaced.

- 3 The resulting completely macro-replaced preprocessing token sequence is not processed as a preprocessing directive even if it resembles one, but all pragma unary operator expressions within it are then processed as specified in 16.9 below.

## 16.3.5 Scope of macro definitions [cpp.scope]

- 1 A macro definition lasts (independent of block structure) until a corresponding #undef directive is encountered or (if none is encountered) until the end of the translation unit. Macro definitions have no significance after translation phase 4.

- 2 A preprocessing directive of the form

  #undef identifier new-line

  causes the specified identifier no longer to be defined as a macro name. It is ignored if the specified identifier is not currently defined as a macro name.

- 3 [Example: The simplest use of this facility is to define a “manifest constant”, as in
  #define TABSIZE 100
  int table[TABSIZE];
  — end example]

- 4 [Example: The following defines a function-like macro whose value is the maximum of its arguments. It has the advantages of working for any compatible types of the arguments and of generating in-line code without the overhead of function calling. It has the disadvantages of evaluating one or the other of its arguments a second time (including side effects) and generating more code than a function if invoked several times. It also cannot have its address taken, as it has no.
  #define max(a, b) ((a) > (b) ? (a) : (b))
  The parentheses ensure that the arguments and the resulting expression are bound properly. — end example]

- 5 [Example: To illustrate the rules for redefinition and reexamination, the sequence
  #define x 3
  #define f(a) (f * (a))
  #undef x
  #define x 2
  #define g f
  #define z z[0]
  #define h g(~
  #define m(a) a(w)
  #define w 0,1
  #define t(a) a
  #define p() int
  #define q(x) x
  #define r(x,y) x ## y
  #define str(x) # x
  ]

  results in

  ```
  f(2 * (y+1)) + f(f(z)) % t(c(t(g)(0) + t)(1);
  g(*(+,3=w) | h & 5 & m
  (f)"m");
  p() i[q)] = { q(1), r(2,3), r(4), r(,5), r(,) };
  char c[2][6] = { str(hello), str() };
  ```

  —end example]

- 6 [Example: To illustrate the rules for creating character string literals and concatenating tokens, the sequence
  #define str(s) # s s
  #define xstr(s) str(s)
  #define debug(s,t) printf("x" # s "= %d, x" # t " = %s", \
  x ## s, x ## t)
  #define INCFILE(x) vers ## x
  #define glue(a, b) a ## b
  #define xglue(a,b) glue(a,b)
  #define HIGHLOW "hello"
  #define LOW "world"
  ]

  ```
  debug(1, 2);
  fputs(str(strcmp("abc\0d", "abc", '\4') // this goes away
  == 0) str(: \0\n), s);
  #include <xstr:(INCFILE(2).h>
  glue(HIGH, LOW);
  xglue(HIGH, LOW)
  ```

  results in

  ```
  printf("x" "1" "%d, x" "2" = "%s", x1, x2);
  fputs(strncmp("abc\0d", "abc", '\4') == 0" : "\0\n", s);
  #include "vers2.h" (after macro replacement, before file access)
  "hello";
  "hello" ", "world"
  ```

  or, after concatenation of the character string literals,

  ```
  printf("x1= %d, x2= %s", x1, x2);
  ```

  ```
  fputs("strncmp(\"abc\\0d\\l", "abc", '\\4') == 0: \\n", s);
  #include "vers2.h" (after macro replacement, before file access)
  "hello";
  "hello, world"
  ```

  Space around the # and ## tokens in the macro definition is optional. — end example]

- 7 [ Example: To illustrate the rules for placemarker preprocessing tokens, the sequence
  #define t(x,y,z) x # y # z
  int j[] = { t(1,2,3), t(4,5), t(6,7), t(8,9),
  t(10,,), t(,11,), t(,12,), t(,,) };
  ]

  results in

  ```
  int j[] = { 123, 45, 67, 89,
  10, 11, 12, };
  ```

  — end example]

- 8 [ Example: To demonstrate the redefinition rules, the following sequence is valid.
  #define OBJ_LIKE (1-1)
  #define OBJ_LIKE /* white space */ (1-1) /* other */
  #define FUNG_LIKE(a) ( a ) /* note the white space */ \
  a /* other stuff on this line
  */ )
  ]

  But the following redefinitions are invalid:

  ```
  #define OBJ_LIKE (0) // invalid token sequence
  #define OBJ_LIKE (1 - 1) // different white space
  #define FUNG_LIKE(b) ( a ) // different parameter usage
  #define FUNG_LIKE(b) ( b ) // different parameter spelling
  ```

  — end example]

- 9 [ Example: Finally, to show the variable argument list macro facilities:
  #define debug(...) fprintf(stderr, __VA_ARGS__)
  #define sloglist(...) puts(#__VA_ARGS__)
  #define report(test, ...) ((test) ? puts(#test) : printf(__VA_ARGS__))
  debug("Flag");
  debug("X = %d\n", x);
  sloglist(The first, second, and third items.);
  report(x>y, "x is %d but y is %d", x, y);
  ]

  results in

  ```
  fprintf(stderr, "Flag");
  fprintf(stderr, "X = %d\n", x);
  puts("The first, second, and third items.");
  ((x>y) ? puts("x>y") : printf("x is %d but y is %d", x, y));
  ```

  — end example]

## 16.4 Line control [cpp.line]

- 1 The string literal of a #line directive, if present, shall be a character string literal.

- 2 The line number of the current source line is one greater than the number of new-line characters read or introduced in translation phase 1 (2.2) while processing the source file to the current token.

- 3 A preprocessing directive of the form

  # line digit-sequence new-line

  causes the implementation to behave as if the following sequence of source lines begins with a source line that has a line number as specified by the digit sequence (interpreted as a decimal integer). If the digit sequence specifies zero or a number greater than 2147483647, the behavior is undefined.

- 4 A preprocessing directive of the form

  # line digit-sequence " s-char-sequence_opt " new-line

  sets the presumed line number similarly and changes the presumed name of the source file to be the contents of the character string literal.

- 5 A preprocessing directive of the form

  # line pp-tokens new-line

  (that does not match one of the two previous forms) is permitted. The preprocessing tokens after line on the directive are processed just as in normal text (each identifier currently defined as a macro name is replaced by its replacement list of preprocessing tokens). If the directive resulting after all replacements does not match one of the two previous forms, the behavior is undefined; otherwise, the result is processed as appropriate.

## 16.5 Error directive [cpp.error]

- 1 A preprocessing directive of the form

  # error pp-tokens_opt new-line

  causes the implementation to produce a diagnostic message that includes the specified sequence of preprocessing tokens, and renders the program ill-formed.

## 16.6 Pragma directive [cpp.pragma]

- 1 A preprocessing directive of the form

  # pragma pp-tokens_opt new-line

  causes the implementation to behave in an implementation-defined manner. The behavior might cause translation to fail or cause the translator or the resulting program to behave in a non-conforming manner. Any pragma that is not recognized by the implementation is ignored.

## 16.7 Null directive [cpp.null]

- 1 A preprocessing directive of the form

  # new-line

  has no effect.

## 16.8 Predefined macro names [cpp.predefined]

- 1 The following macro names shall be defined by the implementation:

  - __cplusplus

    The integer literal 201402L.152)

  - __DATE__

    The date of translation of the source file: a character string literal of the form "Mmm dd yyyy", where the names of the months are the same as those generated by the asctime function, and the first character of dd is a space character if the value is less than 10. If the date of translation is not available, an implementation-defined valid date shall be supplied.

152) It is intended that future versions of this International Standard will replace the value of this macro with a greater value. Non-conforming compilers should use a value with at most five decimal digits.
