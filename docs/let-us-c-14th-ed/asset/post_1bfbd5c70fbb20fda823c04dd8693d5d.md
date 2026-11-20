
## [D] Match the following:

- (a) Literal
- (b) 3.145 Statement terminator
- (c) -6513 Character constant
- (d) 'D' Escape sequence
- (e) 4.25e-3 Input function
- (f) main( ) Function
- (g) %f, %d, %c Integer constant
- (h) ; Address of operator
- (i) Constant Output function
- (j) Variable Format specifier
- (k) & Exponential form
- (l) printf( ) Real constant
- (m) scanf( ) Identifier

## [E] Point out the errors, if any, in the following programs:

```
(a) int main( )
{
    int a, float b, int c ;
    a = 25 ; b = 3.24 ; c = a + b * b - 35 ;
}
```

```
(b) /* Calculation of average
    /* Author: Sanjay */
    /* Place - Whispering Bytes */
    */
    #include <stdio.h>
    int main()
    {
        int a = 35 ; float b = 3.24 ;
        printf( "%d %f %d", a, b + 1.5, 235 ) ;
    }
```

```
(c) #include <stdio.h>
    int main()
    {
        int a, b, c ;
        scanf( " %d %d %d", a, b, c ) ;
    }
```

```
(d) #include <stdio.h>
int main()
{
    int m1, m2, m3
    printf ( "Enter values of marks in 3 subjects" )
    scanf ( "%d %d %d", &m1, &m2, &m3 )
    printf ( "You entered %d %d %d", m1, m2, m3 ) ;
}
```

## [F] Attempt the following:

- (a) Ramesh's basic salary is input through the keyboard. His dearness allowance is 40% of basic salary, and house rent allowance is 20% of basic salary. Write a program to calculate his gross salary.

- (b) The distance between two cities (in km.) is input through the keyboard. Write a program to convert and print this distance in meters, feet, inches and centimeters.

- (c) If the marks obtained by a student in five different subjects are input through the keyboard, write a program to find out the aggregate marks and percentage marks obtained by the student. Assume that the maximum marks that can be obtained by a student in each subject is 100.

- (d) Temperature of a city in Fahrenheit degrees is input through the keyboard. Write a program to convert this temperature into Centigrade degrees.

- (e) The length and breadth of a rectangle and radius of a circle are input through the keyboard. Write a program to calculate the area and perimeter of the rectangle, and the area and circumference of the circle.

- (f) Paper of size A0 has dimensions 1189 mm x 841 mm. Each subsequent size A(n) is defined as A(n-1) cut in half parallel to its shorter sides. Thus paper of size A1 would have dimensions 841 mm x 594 mm. Write a program to calculate and print paper sizes A0, A1, A2, .. A8.

## C Instructions

- Types of Instructions
- Type Declaration Instruction
- Arithmetic Instruction
- Integer and Float Conversions
- Type Conversion in Assignments
- Hierarchy of Operations
- Associativity of Operators
- Control Instructions
- Summary
- Exercise

![](img/ba4d03fb54edbb0717add6d6c33d7c02_37_0.png)

## 2 C Instructions

- Types of Instructions
- Type Declaration Instruction
- Arithmetic Instruction
- Integer and Float Conversions
- Type Conversion in Assignments
- Hierarchy of Operations
- Associativity of Operators
- Control Instruction in C
- Summary
- Exercise

A program is nothing but a set of instructions. The program behaves as per the instructions that we give in it. Different instructions help us achieve different tasks in a program. In the last chapter we saw how to write simple C programs. In these programs knowingly or unknowingly we have used instructions to achieve the intended purpose of the program. In this chapter we would explore the instructions that we have used in these programs.

## Types of Instructions

There are basically three types of instructions in C:

- (a) Type Declaration Instruction – This instruction is used to declare the type of variables used in a C program.
- (b) Arithmetic Instruction – This instruction is used to perform arithmetic operations on constants and variables.
- (c) Control Instruction – This instruction is used to control the sequence of execution of various statements in a C program.

Since, the elementary C programs would usually contain only the type declaration and the arithmetic instructions; we would discuss only these two instructions at this stage. The control instruction would be discussed in detail in the subsequent chapters.

## Type Declaration Instruction

This instruction is used to declare the type of variables being used in the program. Any variable used in the program must be declared before using it in any statement. The type declaration statement is written at the beginning of main( ) function.

```
Ex.: int bas ;
float rs, grosssal ;
char name, code ;
```

There are several subtle variations of the type declaration instruction. These are discussed below:

- (a) While declaring the type of variable we can also initialize it as shown below.

```
int i = 10, j = 25 ;
float a = 1.5, b = 1.99 + 2.4 * 1.44 ;
```

- (b) The order in which we define the variables is sometimes important sometimes not. For example,

```
int i = 10, j = 25 ;
```

is same as

```
int j = 25, i = 10 ;
```

However,

```
float a = 1.5, b = a + 3.1 ;
```

is alright, but

```
float b = a + 3.1, a = 1.5 ;
```

is not. This is because here we are trying to use a before defining it.

- (c) The following statements would work

```
int a, b, c, d ;
a = b = c = 10 ;
```

However, the following statement would not work

```
int a = b = c = d = 10 ;
```

Once again we are trying to use b (to assign to a) before defining it.

## Arithmetic Instruction

A C arithmetic instruction consists of a variable name on the left hand side of = and variable names and constants on the right hand side of =. The variables and constants appearing on the right hand side of = are connected by arithmetic operators like +, -, *, and /. 

```
Ex.: int ad ;
    float kot, delta, alpha, beta, gamma ;
    ad = 3200 ;
    kot = 0.0056 ;
    delta = alpha * beta / gamma + 3.2 * 2 / 5 ;
```

Here,
*, /, -, + are the arithmetic operators.
= is the assignment operator.
2, 5 and 3200 are integer constants.
3.2 and 0.0056 are real constants.
ad is an integer variable.
kot, delta, alpha, beta, gamma are real variables.

The variables and constants together are called ‘operands’. While executing an arithmetic statement the operands on right hand side are operated upon by the ‘arithmetic operators’ and the result is then assigned, using the assignment operator, to the variable on left-hand side.

A C arithmetic statement could be of three types. These are as follows:

- (a) Integer mode arithmetic statement – In this statement all operands are either integer variables or integer constants.

```
Ex.: int i, king, issac, noteit ;
i = i + 1 ;
king = issac * 234 + noteit - 7689 ;
```

- (b) Real mode arithmetic statement – In this statement all operands are either real constants or real variables.

```
Ex.: float queen, antink, si, prin, anoy, roi ;
queen = antink + 23.123 / 4.5 * 0.3442 ;
si = prin * anoy * roi / 100.0 ;
```

- (c) Mixed mode arithmetic statement – In this statement some operands are integers and some operands are real.

```
Ex.: float si, prin, anoy, roi, avg ;
int a, b, c, num ;
si = prin * anoy * roi / 100.0 ;
avg = ( a + b + c + num ) / 4 ;
```

Though Arithmetic instructions look simple to use, one often commits mistakes in writing them. Let us take a closer look at these statements. Note the following points carefully:

- (a) C allows only one variable on left-hand side of =. That is, z, k * I is legal, whereas k * I = z is illegal.

- (b) In addition to the division operator C also provides a modular division operator. This operator returns the remainder on dividing one integer with another. Thus the expression 10 / 2 yields 5, whereas, 10 % 2 yields 0. Note that the modulus operator (%) cannot be applied on a float. Also note that on using % the sign of the remainder is always same as the sign of the numerator. Thus -5 % 2 yields -1, whereas, 5 % -2 yields 1.

- (c) An arithmetic instruction is at times used for storing character constants in character variables.

```
char a, b, d ;
a = 'F' ;
b = 'G' ;
d = '+' ;
```

When we do this, the ASCII values of the characters are stored in the variables. ASCII codes are used to represent any character in memory. For example, ASCII codes of 'F' and 'G' are 01000110 and 01000111. ASCII values are nothing but the decimal equivalent of ASCII codes. Thus ASCII values of 'F' and 'G' are 70 and 71.

- (d) Arithmetic operations can be performed on ints, floats and chars.

Thus the statements,

```
char x, y ;
int z ;
x = 'a' ;
y = 'b' ;
z = x + y ;
```

are perfectly valid, since the addition is performed on the ASCII values of the characters and not on characters themselves. The ASCII values of 'a' and 'b' are 97 and 98, and hence can definitely be added.
