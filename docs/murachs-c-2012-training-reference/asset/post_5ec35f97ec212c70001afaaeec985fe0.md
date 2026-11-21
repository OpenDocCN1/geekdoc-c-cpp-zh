
## How to declare and initialize a variable in two statements

### Syntax

```
type variableName;
variableName = value;
```

### Example

```
int counter;
counter = 1;      // declaration statement
                  // assignment statement
```

## How to declare and initialize a variable in one statement

### Syntax

```
type variableName = value;
```

### Examples

```
int counter = 1;
long numberOfBytes = 20000;
float interestRate = 8.125f;   // f or F indicates a float value
double price = 14.95;
decimal total = 24218.1928m;   // m or M indicates a decimal value
double starCount = 3.65e+9;    // scientific notation
char letter = 'A';             // enclose a character value in single quotes
bool valid = false;
int x = 0, y = 0;              // initialize 2 variables with 1 statement
```

## How to declare and initialize a constant

### Syntax

```
const type ConstantName = value;
```

### Examples

```
const int DaysInNovember = 30;
const decimal SalesTax = .075m;
```

### Description

- A variable stores a value that can change as a program executes, while a constant stores a value that can’t be changed. Before you can use a variable or constant, you must declare its type and assign an initial value to it.

- Common initial values are 0 for variables that store integer values, 0.0 for variables that store decimal values, and false for variables that store Boolean values.

- To declare or initialize more than one variable for a single data type in a single statement, use commas to separate the variable names or assignments.

- To identify literal values as float values, you must type the letter f or F after the number. To identify decimal values, you must type the letter m or M after the number.

- The keywords for data types must be coded with all lowercase letters.

## Naming conventions

- Start the names of variables with a lowercase letter, and capitalize the first letter of each word after the first word. This is known as camel notation.

- Capitalize the first letter of each word of a constant name. This is known as Pascal notation.

Declare and initialize a constant, and that statement must begin with the *const* keyword. In addition, it's a common coding convention to capitalize the first letter in each word of a constant, including the first word. This is known as Pascal notation.

## How to code arithmetic expressions

Figure 4-3 shows how to code *arithmetic expressions*. To create an arithmetic expression, you use the *arithmetic operators* to indicate what operations are to be performed on the *operands* in the expression. An operand can be a literal or a variable.

The first five operators listed in this figure work on two operands. As a result, they're referred to as *binary operators*. For example, when you use the subtraction operator (-), you subtract one operand from the other. In contrast, the last four operators work on one operand. As a result, they're referred to as *unary operators*. For example, you can code the negative sign operator (-) in front of an operand to reverse the value of the operand. You can also code a positive sign operator (+) in front of an operand to return the value of the operand. Since that doesn't change the value of the operand, however, the positive sign is rarely used as a unary operator.

While the addition (+), subtraction (-), and multiplication (*) operators are self-explanatory, the division (/) and modulus (%) operators require some additional explanation. If you're working with integer data types, the division operator returns an integer value that represents the number of times the right operand goes into the left operand. Then, the modulus operator returns an integer value that represents the remainder (which is the amount that's left over after dividing the left operand by the right operand). If you're working with non-integer data types, the division operator returns a value that uses decimal places to indicate the result of the division, which is usually what you want.

When you code an increment (++) or decrement (--) operator, you can *prefix* the operand by coding the operator before the operand. This is illustrated by the last two examples in the first two groups. Then, the operand is incremented or decremented before the result is assigned.

You should realize, though, that you can also *postfix* the operand by coding the operator after the operand. Then, the result is assigned before the operand is incremented or decremented. When an entire statement does nothing more than increment a variable, as in

```
counter++;
```

both the prefix and postfix forms yield the same result.

Since each char variable holds a Unicode character that maps to an integer, you can perform such integer operations on char variables. For instance, this figure shows an example of how you can use the increment operator to change the numeric value of a char variable from 67 to 68. This changes the character from the letter C to the letter D.

## Arithmetic operators

| Operator | Name | Description |
| :--- | :--- | :--- |
| + | Addition | Adds two operands. |
| - | Subtraction | Subtracts the right operand from the left operand. |
| * | Multiplication | Multiplies the right operand and the left operand. |
| / | Division | Divides the right operand into the left operand. If both operands are integers, then the result is an integer. |
| % | Modulus | Returns the value that is left over after dividing the right operand into the left operand. |
| + | Positive sign | Returns the value of the operand. |
| - | Negative sign | Changes a positive value to negative, and vice versa. |
| ++ | Increment | Adds 1 to the operand (x = x + 1). |
| -- | Decrement | Subtracts 1 from the operand (x = x - 1). |

## Examples of arithmetic expressions

```
// Integer arithmetic
int x = 14;
int y = 8;
int result1 = x + y; // result1 = 22
int result2 = x - y; // result2 = 6
int result3 = x * y; // result3 = 112
int result4 = x / y; // result4 = 1
int result5 = x % y; // result5 = 6
int result6 = -y + x; // result6 = 6
int result7 = --y; // result7 = 7, y = 7
int result8 = ++x; // result8 = 15, x = 15

// Decimal arithmetic
decimal a = 8.5m;
decimal b = 3.4m;
decimal result11 = a + b; // result11 = 11.9
decimal result12 = a - b; // result12 = 5.1
decimal result13 = a / b; // result13 = 2.5
decimal result14 = a * b; // result14 = 28.90
decimal result15 = a % b; // result15 = 1.7
decimal result16 = -a; // result16 = -8.5
decimal result17 = --a; // result17 = 7.5, a = 7.5
decimal result18 = ++b; // result18 = 4.4, b = 4.4

// Character arithmetic
char letter1 = 'C'; // letter1 = 'C' Unicode integer is 67
char letter2 = ++letter1; // letter2 = 'D' Unicode integer is 68
```

### Description

- An arithmetic expression consists of one or more operands and arithmetic operators.
- The first five operators above are called binary operators because they operate on two operands. The next four are called unary operators because they operate on just one operand.

## How to code assignment statements

Figure 4-4 shows how you can code an assignment statement to assign a new value to a variable. In a simple assignment statement, you code the variable name, an equals sign, and an expression. This is illustrated by the first group of assignment statements in this figure. Notice that the expression can be a literal value, the name of another variable, or any other type of expression, such as an arithmetic expression. After the expression is evaluated, the result is assigned to the variable.

When you code assignment statements, you sometimes need to code the same variable on both sides of the equals sign as shown in the second group of statements. That way, you use the current value of the variable in an expression and then update the variable by assigning the result of the expression to it. For example, you can easily add 100 to the value of a variable and store the new value in the same variable.

Since it's common to use a variable on both sides of an assignment statement, C# provides the five shorthand assignment operators shown in this figure. These operators are illustrated in the third group of statements. Notice that these statements perform the same functions as the second group of statements. However, the statements that use the shorthand operators are more compact.

If you need to increment or decrement a variable by a value of 1, you can use the increment or decrement operator instead of an assignment statement. For example:

```
month = month + 1;
```

is equivalent to

```
month += 1;
```

which is equivalent to

```
month++;
```

The technique you use is mostly a matter of preference. Of course, the last technique requires the least amount of typing and is most commonly used.
