calculations. Understanding the trade-offs between these types is key to writing efficient and accurate C programs.

+   3. char: This is a character type, used to represent individual characters. `char` variables are typically 1 byte in size, and can represent a character using ASCII encoding. For example, the character 'A' is represented by the number 65. `char` can be signed or unsigned, affecting its range. An unsigned `char` type can represent values from 0 to 255, while a signed `char` can represent values from -128 to 127.

+   4. void: This is a special type that represents the absence of a type. It is typically used to indicate that a function does not return a value or does not take any parameters. For example, a function with a `void` return type does not return a value.

+   5. bool: This is a boolean type, used to represent true or false values. In C, `bool` is not a built-in data type. Instead, it is defined in the `stdbool.h` header file. A `bool` variable can store either `true` (which is equivalent to integer 1) or `false` (which is equivalent to integer 0).

These basic data types form the foundation of data storage in C. Understanding these types and how they work is crucial to writing effective C code.