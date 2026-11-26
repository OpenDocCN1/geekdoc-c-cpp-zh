| UB | Description | Guideline |
|---|---|---|
| 86 | An adjusted parameter type in a function definition is not an object type (6.9.1). | |
| 87 | A function that accepts a variable number of arguments is defined without a parameter type list that ends with the ellipsis notation (6.9.1). | |
| 88 | The } that terminates a function is reached, and the value of the function call is used by the caller (6.9.1). | MSC37-C |
| 89 | An identifier for an object with internal linkage and an incomplete type is declared with a tentative definition (6.9.2). | |
| 90 | The token defined is generated during the expansion of a #if or #elif preprocessing directive, or the use of the defined unary operator does not match one of the two specified forms prior to macro replacement (6.10.1). | |
| 91 | The #include preprocessing directive that results after expansion does not match one of the two header name forms (6.10.2). | |
| 92 | The character sequence in an #include preprocessing directive does not start with a letter (6.10.2). | |
| 93 | There are sequences of preprocessing tokens within the list of macro arguments that would otherwise act as preprocessing directives (6.10.3). | PRE32-C |
| 94 | The result of the preprocessing operator # is not a valid character string literal (6.10.3.2). | |
| 95 | The result of the preprocessing operator ## is not a valid preprocessing token (6.10.3.3). | |
| 96 | The #line preprocessing directive that results after expansion does not match one of the two well-defined forms, or its digit sequence specifies zero or a number greater than 2147483647 (6.10.4). | |
| 97 | A non-STDC #pragma preprocessing directive that is documented as causing translation failure or some other form of undefined behavior is encountered (6.10.6). | |
| 98 | A #pragma STD C preprocessing directive does not match one of the well-defined forms (6.10.6). | |
| 99 | The name of a predefined macro, or the identifier defined, is the subject of a #define or #undef preprocessing directive (6.10.8). | |
| 100 | An attempt is made to copy an object to an overlapping object by use of a library function, other than as explicitly allowed (e.g., memmove) (clause 7). | |