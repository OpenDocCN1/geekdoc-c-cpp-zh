# 8.3.4 Preprocessor Directive Handling

The preprocessor is controlled by directives known as preprocessor directives, which are not a part of C language. A preprocessor directive consists of various preprocessing tokens and begins with a # (pound) symbol. The important points for writing a preprocessor directive are as follows:

+   1. The pound symbol (#) should either be the first character in a source file or the first non-white-space character in a line
+   2. A new-line character ends the preprocessor directive.
+   3. The white-space characters that can appear between the preprocessing tokens within a preprocessing directive are a single-space character or a horizontal tab-space character (i.e. white-space characters like new-line, vertical tab and form feed are not allowed).
+   4. The preprocessor directives can appear anywhere in a program but are generally placed at the beginning of a program before the function main or before the beginning of a particular function.

Table 8.3 illustrates the application of the rules mentioned above for writing an #include directive.

# Table 8.3 | Rules for writing the preprocessor directives

| S.No | Preprocessor directive | Valid or invalid? |
| :--- | :--- | :--- |
| 1. | #include<stdio.h> | Valid, pound symbol is the first character in the source file |
| 2. | #include <stdio.h> | Valid, white-space characters (only space and horizontal tab) can appear within a preprocessor directive |
| 3. | #include<conio.h> | Valid, pound symbol is the first non-white-space character in a line |
| 4. | #include<string.h> | Invalid, as pound symbol is not the first non-white-space character in a line |
| 5. | #include<math.h> #include<stdarg.h> | Invalid, as the first preprocessor directive is not terminated with a new-line character and the second preprocessor directive's pound symbol is not the first non-white-space character |
| 6. | #include <dos.h> | Invalid, as a white-space character between pre-processing tokens within a preprocessor directive cannot be a new-line character |

The various preprocessor directive available in C language are as follows:

+   1. Macro replacement directive (#define, #undef)
+   2. Source file inclusion directive (#include)
+   3. Line directive (#line)
+   4. Error directive (#error)
+   5. Pragma directive (#pragma)
+   6. Conditional compilation directives (#if, #else, #elif, #endif, #ifdef, #ifndef)
+   7. Null directive (# new-line)