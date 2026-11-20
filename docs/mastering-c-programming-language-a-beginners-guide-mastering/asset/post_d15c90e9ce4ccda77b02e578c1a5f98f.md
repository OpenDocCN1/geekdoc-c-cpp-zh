
## STORAGE CLASSES

In a C++ application, a storage class specifies the scope and lifespan of variables and functions. These specifiers come before the type they're changing, and they're put before the type they are changing. The storage classes mentioned here can be utilized in C++ applications.

- auto: For all local variables, the auto storage class is the default storage class.

### Example:

```
{
 int x;
 auto int month;
}
```

- register: The register storage class is used to create local variables that should be kept in a register rather than RAM. The variable's maximum length is equal to the register size; therefore it can't be used with the unary '&' operator.

### Example:

```
{
 register int m;
}
```

- static: The static storage class tells the compiler to keep a local variable alive for the duration of the program instead of creating and deleting it every time it enters and exits scope. As a result of making local variables static, their values are preserved between function calls.

### Example:

```
static int count = 5;
```

- extern: The extern storage class is utilized to give a reference to a worldwide variable that is shared by all application documents. At the point when you use "extern", the variable can't be initialized since everything it does is allude the variable name to a formerly determined capacity address.

At the point when you have a few documents and you pronounce a worldwide variable or capacity that will be utilized in different records also, you'll use extern to offer a reference to the predefined variable or capacity in another form. Just said, extern is utilized in one more code to characterize a worldwide variable or ability.

### Example:

```
extern int c;
```

- mutable: The Modifiable Storage Class is a kind of capacity that can be changed.

Just class objects are influenced by the impermanent specifier, which will be tended to later in this exercise. It permits an item part to supersede the const part member. That is, a const member capacity can alter a mutable part.

## OPERATORS

A symbol that instructs the compiler to do certain mathematical or logical operations is known as an operator. C++ has a large number of built-in operators, including the following:

- Arithmetic Operators
- Relational Operators
- Logical Operators
- Bitwise Operators
- Assignment Operators
- Misc Operators

### Arithmetic Operators

| Operator | Description | Example |
| :--- | :--- | :--- |
| + | Adds two operands | C + D |
| - | Subtracts second operand from the first | C - D |
| * | Multiplies both operands | C * D |
| / | Divides numerator by denominator | C / D |
| % | Modulus Operator and the remainder of after an integer division | D % C |
| ++ | Increment operator increases integer value by one | C++ |
| -- | Decrement operator decreases integer value by one | C-- |

### Relational Operators

| Operator | Description | Example |
| :--- | :--- | :--- |
| == | Condition is set to true if the values of two operands are equal. | (C == D) is not true. |
| != | Checks whether the values of two operands are equal; if they aren't, Condition returns true. | (C != D) is true. |
| > | Checks whether the left operand's value is greater than the right operand's value; if it is, Condition is true. | (C > D) is not true. |
| < | Checks whether the left operand's value is smaller than the right operand's value; if it is, Condition is true. | (C < D) is true. |
| >= | If the left operand's value is larger than or equal to the right operand's value, then Condition is true. | (C >= D) is not true. |
| <= | The Condition is true if the left operand's value is less than or equal to the right operand's value. | (C <= D) is true. |

### Logical Operators

| Operator | Description | Example |
| :--- | :--- | :--- |
| && | The logical AND operator is what it's called. The condition becomes true when both operands are non-zero. | (C && D) is false. |
| \|\| | The logical OR operator is what it's called. Condition is true if one of the two operands is non-zero. | (C \|\| D) is true. |
| ! | It's known as the Logical NOT Operator. Its operand's logical state is reversed when it is used. The Logical NOT operator returns false if a condition is true. | !(C && D) is true. |

### Bitwise Operators

| p | q | p & q | p \| q | p ^ q |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 |

### Assignment Operators

| Operator | Description | Example |
|---|---|---|
| = | The assignment operator is simple. Values from the right side operands are assigned to the left side operand | A = C + D will assign value of C + D into A |
| += | Using the assignment operator AND, The right operand is added to the left operand, and the result is assigned to the left operand. | A += C is equivalent to A = A + C |
| -= | Subtract AND assignment operator. The right operand is subtracted from the left operand, and the result is assigned to the left operand. | A -= C is equivalent to A = A - C |
| *= | The multiply AND assignment operator adds the right and left operands together and assigns the result to the left operand. | C *= A is equivalent to C = C * A |
| /= | Divide AND assignment operator. It divides the left operand with the right operand and assigns the result to the left operand. | A /= C is equivalent to A = A / C |
| %= | The assignment operator AND the modulus, uses two operands to calculate the modulus and assigns the result to the left operand. | A %= C is equivalent to A = A % C |
| <<= | Left shift AND assignment operator. | A <<= 2 is same as A = A << 2 |
| >>= | Right shift AND assignment operator. | A >>= 2 is same as A = A >> 2 |
| &= | Bitwise AND assignment operator. | A &= 2 is same as A = A & 2 |
| ^= | Bitwise exclusive OR and assignment operator. | A ^= 2 is same as A = A ^ 2 |
| \|= | Bitwise inclusive OR and assignment operator. | A \|= 2 is same as A = A \| 2 |

### Misc Operators

| Sr. No | Operator and Description |
|---|---|
| 1 | sizeof<br>The sizeof operation returns the variable's size. For instance, sizeof(a), where a is an integer, returns 4. |
| 2 | Condition? X : Y<br>() is a conditional operator. If Condition is true, the value of X is returned, otherwise, the value of Y is returned. |
| 3 | ,<br>A sequence of operations is done when the comma operator is used. The value of the whole comma expression is the value of the comma-separated list's last expression. |
| 4 | . (dot) and -> (arrow)<br>Individual members of classes, structures, and unions are referenced using member operators. |
| 5 | Cast<br>Casting operations change the data type of a variable. int(2.0000) would, for example, yield 2. |
| 6 | &<br>The address of a variable is returned by the pointer operator. For example, &a, will return the variable's real address. |
| 7 | *<br>A variable is pointed to by the pointer operator *. For example, *var; refers to the variable var. |

### OPERATORS PRECEDENCE

The order in which terms in an expression are grouped is dictated by operator precedence. This affects how an expression is evaluated. Certain operators take precedence over others; for example, the multiplication operator outweighs the addition operator.

| Category | Operator | Associativity |
| :--- | :--- | :--- |
| Postfix | () [] -> .++ -- | Left to right |
| Unary | + - ! ~ ++ -- (type)* & sizeof | Right to left |
| Multiplicative | * / % | Left to right |
| Additive | + - | Left to right |
| Shift | << >> | Left to right |
| Relational | < <= > >= | Left to right |
| Equality | == != | Left to right |
| Bitwise AND | & | Left to right |
| Bitwise XOR | ^ | Left to right |
| Bitwise OR | \| | Left to right |
| Logical AND | && | Left to right |
| Logical OR | \|\| | Left to right |
| Conditional | ?: | Right to left |
| Assignment | = += -= /= %= >>= <<= &= ^= \|= | Right to left |
| Comma | , | Left to right |

## LOOP IN C++

You could find yourself in a situation where you need to run a code block many times. Statements are usually executed in the following order: the first statement in a function is executed first, followed by the second, and so on. Programming languages offer a variety of control structures, allowing for more complicated execution paths.

| Sr. No | Loop Type & Description |
| :--- | :--- |
| 1 | while loop<br>While a given condition is true, it repeats a statement or a set of assertions. Before performing the loop body, it checks the condition. |
| 2 | for loop<br>The code that controls the loop variable is abbreviated by executing a sequence of instructions numerous times. |
| 3 | do...while loop<br>It's similar to a 'while' statement, except it checks the condition at the conclusion of the loop body. |
| 4 | nested loops<br>One or more loops can be used within another 'while', 'for', or do.. while loop.
