+   28. Relational operators, discussed in Chapter 4, can be applied to the `string` type.

+   29. In a string, the position of the first character is 0, the position of the second character is 1, and so on.

+   30. The length of a string is the number of characters in the string.

+   31. In C++[, ] is called the array subscript operator.

+   32. To access an individual character within a string, use the array subscript operator together with the position of the character.

+   33. The `string` type contains functions such as `append`, `clear`, `compare`, `erase`, `find`, `find_first_of`, `find_first_not_of`, `insert`, `length`, `replace`, `size`, `substr`, and `swap` to manipulate strings. These functions are described in Table 7-1.

# EXERCISES

The number in parentheses at the end of an exercise refers to the learning objective listed at the beginning of the chapter.

+   1. Mark the following statements as true or false. (1)
+   a. The following is a valid C++ enumeration type: (1)
+   `enum romanNumerals {I, V, X, L, C, D, M};`
+   b. Given the declaration:
+   `enum cars {FORD, GM, TOYOTA, HONDA};`
+   `cars domesticCars = FORD;`
+   the statement:
+   `domesticCars = domesticCars + 1;`
+   sets the value of `domesticCars` to GM. (1, 2)
+   c. The values in the domain of an enumeration type are called enumerators. (1)
+   d. The only arithmetic operations allowed on the enumeration type are increment and decrement. (2)
+   e. You can input the value of an enumeration type directly from a standard input device. (4)
+   f. A function can return a value of an enumeration type. (6)
+   g. The following are legal C++ statements in the same block of a C++ program: (1)
+   `enum mathStudent {BILL, JOHN, LISA, RON, CINDY, SHELLY};`
+   `enum historyStudent {AMANDA, BOB, JACK, TOM, SUSAN};`
+   h. The following statement creates an anonymous type: (8)
+   `enum {A, B, C, D, F} studentGrade;`
+   i. You can use a namespace mechanism with header files with the extension h. (10)