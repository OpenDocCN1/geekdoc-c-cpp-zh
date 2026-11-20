
- (d) A real constant in C can be expressed in both Fractional and Exponential forms.
- (e) A character variable can at a time store only one character.
- (f) The maximum value that an integer constant can have varies from one compiler to another.
- (g) Usually, all C statements are written in small case letters.
- (h) Spaces may be inserted between two words in a C statement.
- (i) Spaces cannot be present within a variable name.
- (j) C programs are converted into machine language with the help of a program called Editor.
- (k) Most development environments provide an Editor to type a C program and a Compiler to convert it into machine language.
- (l) int, char, float, real, integer, character, char, main, printf and scanf are keywords.

### [D] Match the following pairs:

| Item | Option | Description |
|------|--------|-------------|
| (a) \n | (1) | Literal |
| (b) 3.145 | (2) | Statement terminator |
| (c) -6513 | (3) | Character constant |
| (d) 'D' | (4) | Escape sequence |
| (e) 4.25e-3 | (5) | Input function |
| (f) main( ) | (6) | Function |
| (g) %f, %d, %c | (7) | Integer constant |
| (h) ; | (8) | Address of operator |
| (i) Constant | (9) | Output function |
| (j) Variable | (10) | Format specifier |
| (k) & | (11) | Exponential form |
| (l) printf( ) | (12) | Real constant |
| (m) scanf( ) | (13) | Identifier |

### [E] Point out the errors, if any, in the following programs:

```
(a) int main( )
{
    int a ; float b ; int c ;
    a = 25 ; b = 3.24 ; c = a + b * b - 35 ;
}
```

```
(b) #include<stdio.h>
int main( )
{
    int a = 35 ; float b = 3.24 ;
    printf ( "%d %f %d", a, b + 1.5, 235 ) ;
}
```

```
(c) #include <stdio.h>
#include <main()>
{
    int a, b, c ;
    scanf ( "%d %d %d", a, b, c ) ;
}
```

```
(d) #include <stdio.h>
int main()
{
    int m1, m2, m3
    printf ( "Enter values of marks in 3 subjects" )
    scanf ( "%d %d %d", &m1, &m2, &m3 )
    printf ( "You entered %d %d %d", m1, m2, m3 )
}
```

### [F] Attempt the following questions:

- (a) Temperature of a city in Fahrenheit degrees is input through the keyboard. Write a program to convert this temperature into Centigrade degrees.

- (b) The length and breadth of a rectangle and radius of a circle are input through the keyboard. Write a program to calculate the area and perimeter of the rectangle, and the area and circumference of the circle.

- (c) Paper of size A0 has dimensions 1189 mm x 841 mm. Each subsequent size A(n) is defined as A(n-1) cut in half, parallel to its shorter sides. Thus, paper of size A1 would have dimensions 841 mm x 594 mm. Write a program to calculate and print paper sizes A0, A1, A2, ... A8.

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_34_0.png)

- 3 top reasons for learning C :
  - Good base for learning C++, C# or Java later
  - Unix, Linux, Windows, Gaming frameworks are written in C
  - Embedded systems programs are written in C

- Constants = Literals -> Cannot change
- Variables = Identifiers -> May change

- Types of variables and constants : 1) Primary 2) Secondary

- 3 types in Primary : 1) Integer 2) Real (float) 3) Character

- Ranges :

- 1) 2-byte integers : -32768 to +32767

- 2) 4-byte integers : -2147483648 to +2147483647

- 3) floats : -3.4 x 10^38 to +3.4 x 10^38

- In a char constant, both quotes must slant to the left, like 'A'

- Variable has two meanings :

- 1) It is an entity whose value can change

- 2) It is a name given to a location in memory

- Variable names are case-sensitive and must begin with an alphabet

- Total keywords = 32. Example char, int, float, etc.

- printf() is a function that can print multiple constants and variables

- Format specifiers in printf(), scanf() : int - %i, float - %f, char - %c

- main() is a function that must always return an integer value :

- 0 - if it meets success, 1 - if it encounters failure

- void main() is wrong. Correct form is int main()

- Use /* ..... */ or // for a comment in a program

- & is 'address of' operator and must be used before a variable in scanf()

## 2 C Instructions

![](img/514a0dd9e574c2180d1bdfd5c1b238ae_36_0.png)

> "On your mark, get set, go..."

Captain of a Cricket team is as good as his team. If the team is not good enough, captain alone cannot do much. Same is the case with C programming. Unless you know the instructions that it offers, you can hardly write a good program. This chapter discusses these instructions...

- Types of Instructions
- Type Declaration Instruction
- Arithmetic Instruction
- Integer and Float Conversions
- Type Conversion in Assignment
- Hierarchy of Operations
- Associativity of Operators
- Control Instructions
- Programs
- Exercises
- KanNotes

### Types of Instructions

There are three types of instructions in C:

- (a) Type Declaration Instruction – This instruction is used to declare the types of variables used in a C program.
- (b) Arithmetic Instruction – This instruction is used to perform arithmetic operations on constants and variables.
- (c) Control Instruction – This instruction is used to control the sequence of execution of various statements in a C program.

Let us now take a closer look at these instructions.

### Type Declaration Instruction

This instruction is used to declare the types of variables being used in the program. The type declaration instruction is written at the beginning of main() function. A few examples are shown below.

```
int bas ;
float rs, grosssal ;
char name, code ;
```

Here are a few subtle variations of the type declaration instruction...

- (a) While declaring the type of a variable, we can also initialize it as shown below.

```
int i = 10, j = 25 ;
float a = 1.5, b = 1.99 + 2.4 * 1.44 ;
```

- (b) A variable must stand defined before using it. The following statement is illegal since we are using variable a before defining it.

```
float b = a + 3.1, a = 1.5 ;
```

- (c) The following statements would work:

```
int a, b, c, d ;
a = b = c = 10 ; /* each variable would be assigned a value 10 */
```

However, the following statement would not work:

```
int a = b = c = d = 10 ;
```

The error is we are trying to use b (to assign to a) before defining it.

### Arithmetic Instruction

An arithmetic instruction in C consists of a variable name on the left hand side of = and variable names and constants connected using operators on the right hand side of =.

```
Ex.: int ad ;
float kot, delta, alpha, beta, gamma ;
ad = 3200 ;
kot = 0.0056 ;
delta = alpha * beta / gamma + 3.2 * 2 / 5 ;
```

Here,
*, /, -, + are the arithmetic operators.
= is an assignment operator.
2, 5 and 3200 are integer constants.
3.2 and 0.0056 are real constants.
ad is an integer variable.
kot, delta, alpha, beta, gamma are real variables.

The variables and constants together are called ‘operands’. While executing an arithmetic statement, the operands on right hand side are operated upon by the ‘arithmetic operators’ and the result is assigned, using an assignment operator, to the variable on left-hand side.

An arithmetic statement in C could be of three types. These are as follows:

- (a) Integer mode arithmetic statement – In this statement, all operands are either integer variables or integer constants.

```
Ex.: int j, king, issac, noteit ;
i = i + 1 ;
```

```
king = issac * 234 + noteit - 7689 ;
```

- (b) Real mode arithmetic statement – In this statement, all operands are either real constants or real variables.

```
Ex.: float qbee, antink, si, prin, anoy, roi ;
qbee = antink + 23.123 / 4.5 * 0.3442 ;
si = prin * anoy / 100.0 ;
```

- (c) Mixed mode arithmetic statement – In this statement, some operands are integers and some operands are real.

```
Ex.: float si, prin, anoy, roi, avg ;
int a, b, c, num ;
si = prin * anoy * roi / 100.0 ;
avg = ( a + b + c + num ) / 4 ;
```

Note the following points about Arithmetic instructions carefully:

- (a) C allows only one variable on left-hand side of =. That is, z = k * l is legal, whereas k * l = z is illegal.

- (b) In addition to the division operator, C also provides a **modular division** operator. This operator returns the remainder on dividing one integer with another. Thus, the expression 10 / 2 yields 5, whereas, 10 % 2 yields 0.

Note that the modulus operator (%) cannot be used with floats. Also note that on %, sign of the remainder is always same as the sign of the numerator. Thus -5 % 2 yields -1, whereas, 5 % -2 yields 1.

- (c) Arithmetic operations can be performed on **ints**, **floats** and **chars**. Thus, the following statements are valid.

```
char x = 'a', y = 'b' ;
int z = x + y ;
```

ASCII codes are used to represent any character in memory, ASCII codes of 'a' and 'b' are 01100001 and 01100010. Their decimal equivalents are 97 and 98. The addition is performed on these decimal values and not on characters themselves.
