2.7 What are the benefits of using named constants? Declare an int constant SIZE with value 20.

2.8 Translate the following algorithm into C++ code: Step 1: Declare a double variable named miles with initial value 100. Step 2: Declare a double constant named KILOMETERS_PER_MILE with value 1.609. Step 3: Declare a double variable named kilometers, multiply miles and KILOMETERS_PER_MILE, and assign the result to kilometers. Step 4: Display kilometers to the console. What is kilometers after Step 4?

# 2.8 Numeric Data Types and Operations

C++ has nine numeric types for integers and floating-point numbers with operators +, -, *, /, and %.

# 2.8.1 Numeric Types

Every data type has a range of values. The compiler allocates memory space for each variable or constant according to its data type. C++ provides primitive data types for numeric values, characters, and Boolean values. This section introduces numeric data types and operations. Table 2.1 lists the numeric data types with their typical ranges and storage sizes.

| Name | Synonym | Range | Storage Size |
| :--- | :--- | :--- | :--- |
| short | short int | -2^15 to 2^15-1 (-32, 768 to 32,767) | 16-bit signed |
| unsigned short | unsigned short int | 0 to 2^16-1 (65535) | 16-bit unsigned |
| int signed | | -2^31 to 2^31-1 (-2147483648 to 2147483647) | 32-bit |
| unsigned int | unsigned int | 0 to 2^32-1 (4294967295) | 32-bit unsigned |
| long | long int | -2^31 (-2147483648) to 2^31-1 (2147483647) | 32-bit signed |
| unsigned long | unsigned long int | 0 to 2^32-1 (4294967295) | 32-bit unsigned |
| float | | Negative range: -3.402823E+38 to -1.4E-45 Positive range: 1.4E-45 to 3.402823E+38 | 32-bit IEEE 754 |
| double | | Negative range: -1.7976931348623157E+308 to -4.9E-324 Positive range: 4.9E-324 to 1.7976931348623157E+308 | 64-bit IEEE 754 |
| long double | | Negative range: -1.18E+4932 to -3.37E-4932 Positive range: 3.37E-4932 to 1.18E+4932 Significant decimal digits: 19 | 80-bit |