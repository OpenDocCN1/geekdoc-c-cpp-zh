
## 3. Increment operator

- a. The increment operator can appear towards the left side or towards the right side of its operand. If it appears towards the left side of its operand (e.g. ++a), it is known as the pre-increment operator. If it appears towards the right side of its operand (e.g. a++), it is known as the post-increment operator.

- b. The increment operator can only be applied to an operand that has a modifiable l-value. If it is applied to an operand that does not have a modifiable l-value, there will be ‘L-value required’ error. Try executing the code listed in Program 2-2.

| Line | Prog 2-2.c | Output window |
|---|---|---|
| 1 | //Increment/ Decrement operator’s operand | Compilation error "L-value required" |
| 2 | #include<stdio.h> | Reasons: |
| 3 | main() | • Operand of increment/decrement |
| 4 | { | operator should have a modifiable |
| 5 | int a; | l-value |
| 6 | a=++2; | • 2 is a constant and does not have |
| 7 | printf("The result of application of pre-increment operator is %d",a); | modifiable l-value |
| 8 | } | What to do? |
| | | • Create a variable b, place value 2 in |
| | | it and instead of ++2 write ++b |

Program 2-2 | A program to illustrate that operand of increment/decrement operator should have a modifiable l-value

- c. ++a or a++ is equivalent to a=a+1.

- d. The difference between pre-increment and post-increment lies in the point at which the value of its operand is incremented.

  - i. In case of the pre-increment operator, first the value of its operand is incremented and then it is used for the evaluation of expression.

  - ii. In case of the post-increment operator, the value of operand is used first for the evaluation of the expression and after its use, the value of the operand is incremented.

The difference between two versions of increment operator is shown in the code listed in Program 2-3.

| Line | Prog 2-3.c | Output window |
|---|---|---|
| 1 | //Difference between Pre-increment and Post-increment | a=3, b=3, c=3, d=2 |
| 2 | #include<stdio.h> | Reasons: |
| 3 | main() | • The value of a is incremented and |
| 4 | { | then it is assigned to c as a is pre- |
| 5 | int a=2, b=2,c,d; | incremented |
| 6 | c=++a; | • The value of b is assigned to d before |
| 7 | d=b++; | it is incremented as b is post-incremented |
| 8 | printf("a=%d,b=%d,c=%d,d=%d",a,b,c,d); | |
| 9 | } | |

Program 2-3 | A program that illustrates the difference between pre-increment and post-increment

- e. Increment operator is a token, i.e. one unit. There should be no white-space character between two ‘+’ symbols. If white space is placed between two ‘+’ symbols, they become two unary plus (+) operators. Execute the code listed in Program 2-4 to understand the significance of white-space character.

| Line | Prog 2-4.c | Output window |
|---|---|---|
| 1 | //++ is a token. Don’t place white space in between + symbols | The result of evaluation is 2 |
| 2 | #include<stdio.h> | Remark: |
| 3 | main() | • There will be no compilation error as in Program 2-2 because the expression a = ++2 does not have an increment operator. Instead it has two unary plus operators, which can be applied on an operand that does not have a modifiable l-value |
| 4 | { | |
| 5 | int a; | |
| 6 | a=++2; | |
| 7 | printf("The result of evaluation is %d",a); | |
| 8 | } | |

Program 2-4 | A program that illustrates the significance of white-space character in increment operator

Tokens are the basic building blocks of a source code. Characters are combined into tokens according to the rules of the programming language. There are five classes of tokens: identifiers, reserved words, operators, separators and constants.

## 4. Decrement operator

- a. The decrement operator can appear towards the left side or towards the right side of its operand. If it appears towards the left side of its operand (e.g. --a), it is known as the pre-decrement operator. If it appears towards the right side of its operand (e.g. a--), it is known as the post-decrement operator.

- b. The decrement operator can only be applied to an operand that has a modifiable l-value. If it is applied on an operand that does not have a modifiable l-value, there will be a compilation error ‘L-value required’.

- c. --a or a-- is equivalent to a=a-1.

- d. The difference between pre-decrement and post-decrement lies in the point at which the value of their operand is decremented.

  - i. In case of the pre-decrement operator, first the value of its operand is decremented and then used for the evaluation of the expression in which it appears.

  - ii. In case of the post-decrement operator, first the value of the operand is used for the evaluation of the expression in which it appears and then its value is decremented.

- e. Decrement operator is a token, i.e. one unit. There should be no white-space character between two ‘-’ symbols. If white space is placed between two ‘-’ symbols, they become two unary minus (-) operators.

## 5. Division operator

- a. The division operator is used to find the quotient.

| Line | Prog 2-5.c | Output window |
|---|---|---|
| 1 | //Diff between Pre-decrement & Post-decrement operator | a=b, b=c, d=e=2 |
| 2 | #include<stdio.h> | Reasons: |
| 3 | main() | • The value of a is decremented and then it is assigned to c as a is pre-decremented |
| 4 | { | • The value of b is assigned to d before it is decremented as b is post-decremented |
| 5 | int a=2, b=2,c,d; | |
| 6 | c=--a; | |
| 7 | d=b--; | |
| 8 | printf("a=%d,b=%d,c=%d,d=%d",a,b,c,d); | |
| 9 | } | |

Program 2-5 | A program that illustrates the difference between pre-decrement and post-decrement

- b. The sign of the result of evaluation of the division operator depends upon the sign of both the numerator as well as the denominator. If both are positive, the result will be positive. If both are negative, the result will be positive. If either of the two is negative, the result will be negative. For example: 4/3=1, -4/3=-1, 4/-3=-1 and -4/-3=1. This can be observed by executing the code listed in Program 2-6.

| Line | Prog 2-6.c | Output window |
|---|---|---|
| 1 | //Sign of the result of division operator | Sign of the result of division operator: |
| 2 | #include<stdio.h> | 4/3=1, -4/3=-1 |
| 3 | main() | 4/-3=-1, -4/-3=1 |
| 4 | { | |
| 5 | printf("Sign of the result of division operator:\n"); | Remark: |
| 6 | printf("4/3=%d, -4/3=%d\n",4/3,-4/3); | • The sign of the result of evaluation of |
| 7 | printf("4/-3=%d, -4/-3=%d\n",4/-3,-4/-3); | the division operator depends upon |
| | | the sign of the numerator as well as |
| | | the denominator |

Program 2-6 | A program that illustrates the sign of result of division operator

## 6. Modulus operator

- a. The modulus operator is used to find the remainder.

- b. The operands of modulus operator (i.e. %) must be of integer type. Modulus operator cannot have operands of floating point type. Try executing the code listed in Program 2-7.

| Line | Prog 2-7.c | Output window |
|---|---|---|
| 1 | //Operands of the modulus operator must be of integer type | Compilation error "Illegal use of floating point in the function main" |
| 2 | #include<stdio.h> | Reason: |
| 3 | main() | • Operands of modulus operator |
| 4 | { | should be of integer type |
| 5 | int a; | |
| 6 | a=2%3.0; | What to do? |
| 7 | printf("The value of a is %d",a); | • Write 3 instead of 3.0 or type cast 3.0 |
| 8 | } | to int by writing (int)3.0 |

Program 2-7 | A program to illustrate that the operands of modulus operator must be of integer type

- c. The sign of the result of evaluation of modulus operator depends only upon the sign of the numerator. If the sign of the numerator is positive, the sign of the result will be positive else negative. For example: 4%3=-1, 4%-3=-1, 4%-3=-1 and -4%-3=-1. This can be observed by executing the code listed in Program 2-8.

| Line | Prog 2-8.c | Output window |
|---|---|---|
| 1 | //Sign of the result of modulus operator | Sign of the result of modulus operator: |
| 2 | #include<stdio.h> | 4%3=1, 4%-3=1 |
| 3 | main() | 4%-3=-1, 4%-3=-1 |
| 4 | { | Remarks: |
| 5 | printf("Sign of the result of modulus operator=\n"); | • The sign of the result of evaluation of the modulus operator depends only upon the sign of the numerator |
| 6 | printf("4%3=%d, 4%-3=%d\n", 4%3, 4%-3); | • The % sign marks the beginning format specifier. If it is to be actually printed, use it twice. Refer Question number 16, Chapter 1 |
| 7 | printf("4%-3=%d, -4%-3=%d\n", 4%-3, -4%-3); | |
| 8 | } | |

Program 2-8 | A program that illustrates the sign of result of modulus operator

### 2.4.2.2 Relational Operators

Relational operators are used to compare two quantities (i.e. their operands). There are six relational operators in C, which are given in Table 2.2.

| S.No | Operator | Name of operator | Category | -ary of operator | Precedence among relational class | Associativity |
|---|---|---|---|---|---|---|
| 1. | < > <= >= | Less than Greater than Less than or equal to Greater than or equal to | Relational operators | Binary | Level-I | L->R |
| 2. | == != | Equal to Not equal to | Equality operators | Binary | Level-II | L->R |

The important points about the relational operators are as follows:

- 1. There should be no white-space character between two symbols of a relational operator.

- 2. The result of evaluation of a relational expression (i.e. involving relational operator) is a boolean constant, i.e. 0 or 1.

- 3. Each of the relational operators yields 1 if the specified relation is true and 0 if it is false.

- 4. The expression a<b<c is valid and is not interpreted as in ordinary mathematics. Since the less than operator (i.e. <) is left-to-right associative, the expression is interpreted as (a<b)<c. This means that if a is less than b, compare 1 with c, otherwise, compare 0 with c.

- 5. An expression that involves a relational operator forms a condition. For example, a<b is a condition.
