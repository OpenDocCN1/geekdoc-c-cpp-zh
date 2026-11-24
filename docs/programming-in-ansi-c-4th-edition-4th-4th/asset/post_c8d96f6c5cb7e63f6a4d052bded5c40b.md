
## Review Questions

- 3.1 State whether the following statements are true or false.
  - (a) All arithmetic operators have the same level of precedence.
  - (b) The modulus operator % can be used only with integers.
  - (c) The operators <=, >= and == all enjoy the same level of priority.
  - (d) During modulo division, the sign of the result is positive, if both the operands of the same sign.
  - (e) In C, if a data item is zero, it is considered false.
  - (f) The expression ((c >= y)) is same as the expression x >= y.
  - (g) The expression (z >= k) consists of only one operand with no operators.
  - (h) A unary expression is used to decide which of several different expressions is evaluated first.
  - (i) An expression statement is terminated with a semicolon.
  - (j) During the evaluation of mixed expressions, an implicit cast is generated automatically.
  - (k) An explicit cast can be used to change the expression.
  - (l) Parentheses can be used to change the order of evaluation expressions.

- 3.2 Fill in the blanks with appropriate words.
  - (a) The expression containing all the integer operands is called ______ expression.
  - (b) The operator ______ cannot be used with real operands.
  - (c) C supports as many as ______ relational operators.
  - (d) An expression that combines two or more relational expressions is termed a ______ expression.
  - (e) The ______ operator returns the number of bytes the operand occupies.
  - (f) The order of evaluation can be changed by using ______ in an expression.
  - (g) The use of ______ on a variable can change its type in the memory.
  - (h) ______ is used to determine the order in which different operators in an expression are evaluated.

- 3.3 Given the statement int a = 10, b = 20, c; determine whether each of the following statements are true or false.
  - (a) The statement a = 10, is valid.
  - (b) The expression a + 4 % * 6/2 evaluates to 11.
  - (c) The expression b + 3/2 * 2/2 evaluates to 20.
  - (d) The statement a = b; gives the values 30 to a and 20 to b.
  - (e) The statement ++a++; gives the value 12 to a.
  - (f) The statement a = 10.5; gives the value 10 to a.

- 3.4 Declared a as int and b as float, state whether the following statements are true or false.
  - (a) The statement a = 1/3 + 1/3 + 1/3; assigns the value 1 to a.
  - (b) The statement b = 1/3.0 + 1/3.0 + 1/3.0; assigns a value 1.0 to b.
  - (c) The statement b = 1/3.0 * 3 gives a value 1.0 to b.
  - (d) The statement b = 1/3.0 + 2.0/3.0 assigns a value 1.0 to b.
  - (e) The statement a = 15/10.0 + 3/2; assigns a value 3 to a.

- 3.5 Which of the following expressions are true?
  - (a) 5.5 >= 5 > 1 | 1 + 3 == 5
  - (b) 5 > 4 || 10 | 20 && 3 > 5
  - (c) 5 * 10 | 10 < 20 && a < 5
  - (d) (10 == 15 && 10 < 20) || 15 > 30

- 3.6 Which of the following arithmetic expressions are valid? If valid, give the value of the expression; otherwise give reason.
  - (a) 25 % 2
  - (b) -94 + 5
  - (c) 7.5 % 3
  - (d) 14 % 3 == 7 % 2
  - (e) -14 % 3
  - (f) 15.25 + -5.0
  - (g) (5 / 3) * 3 + 5 % 3
  - (h) 21 % (int)4.5

- 3.7 Write C assignment statements to evaluate the following equations:
  - (a) Area = πr^2 + 2πrh
  - (b) Torque = (m1 * m2 * g) / (m1 + m2)
  - (c) Side = sqrt(a^2 + b^2 - 2ab cos(x))
  - (d) Energy = mass [ acceleration * height + (velocity)^2 / 2 ]

- 3.8 Identify unnecessary parentheses in the following arithmetic expressions.
  - (a) ((x - (y) / z) * ((5) * 8) + 25
  - (b) ((x - y) * p) + q
  - (c) (m / n) + (-(x - y))
  - (d) d * (x + y)

- 3.9 Find errors, if any, in the following assignment statements and rectify them.
  - (a) x = y = z = 0.5, 2.0, -5.75;
  - (b) n = m * a * 5;
  - (c) y = sqrt(100);
  - (d) p = x / y;
  - (e) s = /5;
  - (f) a = b + c <= 2

- 3.10 Determine the value of each of the following logical expressions if a = 5, b = 10 and c = 5
  - (a) a == b && a < c
  - (b) a < c && a < c
  - (c) a == c || b > a
  - (d) b > 15 && c < 0 || a > 0
  - (e) (a / 2.0 == 0.0 && b / 2.0 == 0.0) || c < 0.0

- 3.11 What is the output of the following program?

  ```c
  main()
  {
      char x;
      int y;
      x = 100;
      y = 125;
      printf("%c\n", x);
      printf("%d\n", y);
      printf("%d\n", x);
      printf("%d\n", y);
  }
  ```

- 3.12 Find the output of the following program?

  ```c
  main()
  {
      int x = 100;
      printf("%d\n", 10 + x++);
      printf("%d\n", 10 + ++x);
  }
  ```

- 3.13 What is printed by the following program?

  ```c
  main()
  {
      int x = 5, y = 10, z = 10;
      x = y = z;
      printf("%d\n", x);
  }
  ```

- 3.14 What is the output of the following program?

  ```c
  main()
  {
      int x = 100, y = 200;
      printf("%d", (x > y) ? x : y);
  }
  ```

- 3.15 What is the output of the following program?

  ```c
  main()
  {
      unsigned x = 1;
      signed char y = -1;
      if (x > y)
          printf("x > y");
      else
          printf("x <= y");
  }
  ```

  Did you expect this output? Explain.

- 3.16 What is the output of the following program? Explain the output.

  ```c
  main()
  {
      int x = 10;
      if (x = 20)
          printf("TRUE");
      else
          printf("FALSE");
  }
  ```

- 3.17 What is the error in each of the following statements?
  - (a) if (m = 1 & n != 0)
      printf("OK");
  - (b) if (x <= 5)
      printf("Jump");

- 3.18 What is the error, if any, in the following segment?

  ```c
  int x = 10;
  float y = 4.25;
  x = y * x;
  ```

- 3.19 What is printed when the following is executed?

  ```c
  for (m = 0; m < 3; m++)
      printf("%d\n", (m % 2) ? m : m / 2);
  ```

- 3.20 What is the output of the following segment when executed?

  ```c
  int m = 14, n = 3;
  printf("%d\n", m / n * 10);
  n = m;
  printf("%d\n", m / n * 10);
  ```

## Programming Exercises

- 3.1 Given the values of the variables x, y and z, write a program to rotate their values such that x has the value of y, y has the value of z, and z has the value of x.

- 3.2 Write a program that reads a floating-point number and then displays the right-most digit of the integral part of the number.

- 3.3 Modify the above program to display the two right-most digits of the integral part of the number.

- 3.4 Write a program that will obtain the length and width of a rectangle from the user and compute its area and perimeter.

- 3.5 Given an integer number, write a program that displays the number as follows:
  First line : all digits
  Second line : all except first digit
  Third line : all except first two digits
  .....
  Last line : The last digit

  For example, the number 5678 will be displayed as:

  ```
  5 6 7 8
  6 7 8
  7 8
  8
  ```

- 3.6 The straight-line method of computing the yearly depreciation of the value of an item is given by

  ![](img/acff8e5ea467309778ced9af87769659_46_0.png)

  Write a program to determine the salvage value of an item when the purchase price, years of service, and the annual depreciation are given.

- 3.7 Write a program that will read a real number from the keyboard and print the following output in one line:

  | Smallest integer | The given number | Largest integer not less than the number |
  |---|---|---|
  | | | |

- 3.8 The total distance travelled by a vehicle in t seconds is given by distance = u t + a t^2/2

  Where u is the initial velocity (metres per second), a is the acceleration (metres second^2). Write a program to evaluate the distance travelled at regular intervals of time, given the values of u and a. The program should provide the flexibility to the user to select his own time intervals and repeat the calculations for different values of u and a.

- 3.9 In inventory management, the Economic Order Quantity for a single item is given by EQO =

  ![](img/acff8e5ea467309778ced9af87769659_46_1.png)

  and the optimal Time Between Orders TBO =

  ![](img/acff8e5ea467309778ced9af87769659_46_2.png)

  Write a program to compute EQO and TBO, given demand rate (items per unit time), setup costs (per order), and the holding cost (per item per unit time).

- 3.10 For a certain electrical circuit with an inductance L and resistance R, the damped natural frequency is given by Frequency =

  ![](img/acff8e5ea467309778ced9af87769659_46_3.png)

  It is desired to study the variation of this frequency with C (capacitance). Write program to calculate the frequency for different values of C starting from 0.01 to 0.1 in steps of 0.01.

- 3.11 Write a program to read a four digit integer and print the sum of its digits.
  Hint: Use / and % operators.

- 3.12 Write a program to print the size of various data types in C.

- 3.13 Given three values, write a program to read three values from keyboard and print out the largest of them without using if statement.

- 3.14 Write a program to read two integer values m and n and to decide and print whether m is a multiple of n.

- 3.15 Write a program to read three values using scanf statement and print the following results:
  - (a) Sum of the values
  - (b) Average of the three values
  - (c) Largest of the three
  - (d) Smallest of the three

- 3.16 The cost of one type of mobile service is Rs. 250 plus Rs. 1.25 for each call made over and above 100 calls. Write a program to read customer codes and calls made and print the bill for each customer.

- 3.17 Write a program to print a table of sin and cos functions for the interval from 0 to 180 degrees in increments of 15 as shown below.

  | x(degrees) | sin(x) | cos(x) |
  |---|---|---|
  | 0 | ...... | ...... |
  | 15 | ...... | ...... |
  | ... | ... | ... |
  | 180 | ...... | ...... |

- 3.18 Write a program to compute the values of square-roots and squares of the numbers 0 to 100 in steps 10 and print the output in a tabular form as shown below.

  | Number | Square-root | Square |
  |---|---|---|
  | 0 | 0 | 0 |
  | ... | ... | ... |
  | 100 | 10 | 10000 |

- 3.19 Write a program that determines whether a given integer is odd or even and displays the number and description on the same line.

- 3.20 Write a program to illustrate the use of cast operator in a real life situation.
