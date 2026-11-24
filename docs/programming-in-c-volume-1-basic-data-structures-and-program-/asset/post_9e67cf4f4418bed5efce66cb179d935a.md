
subtraction until the dividend is smaller than the divisor and the remaining part is called the remainder. Using the remainder operation can simplify algorithms as well.

However, writing arithmetic expressions in C is different from writing them in mathematics as shown in Figure 3.50. In particular, the multiplication operator cannot be omitted and we can use parentheses to override precedence.

| Mathematical expressions | Expressions | Notes |
|---|---|---|
| a-b-c | a-b-c | |
| 1/x^2 | 1/(x*x) | Multiplication operator can't be omitted<br>Use parentheses to override precedence |
| a±b | (a+b)/(c+d) | |
| c+d | | |
| b^2-4ac=0 | b*b-4*a*c | |

Figure 3.50: Mathematical expressions and C expressions.

## Example 3.9 Example of arithmetic operations

Define two integers a and b, with initial values 7 and 3, respectively. Output sum, difference, product, quotient, remainder, and mean of them onto the screen.

### [Analysis]

The program and output are shown in Figure 3.51. We can write expressions inside formatted output function printf() to output results.

```
#include<stdio.h>
#include<math.h>
void main()
{
    int a=7;
    int b=3;
    printf("%d ",a+b); // Compute and output sum of a and b
    printf("%d ",a-b); // Compute and output difference of a and b
    printf("%d ",a*b); // Compute and output product of a and b
    printf("%d ",a/b); // Compute and output quotient of a and b
    printf("%d ",a%b); // Compute and output remainder of a divided by b
    printf("%d ",(a+b)/2); // Compute and output average of a and b
    return 0;
}
```

Figure 3.51: Example of arithmetic operations.

The output is a sequence of integers. Without the program, we won't be able to tell which is the sum or the product.

To get clearer results, we can add texts in the output function as shown in Figure 3.52. Note that the integer division on line 10, which is 7 / 3, yields 2. Use of printf() function is covered in detail in the chapter "Input/Output."

```
#include<stdio.h>
int main(void)
{
  int a=7;
  int b=3;

  printf("a+b=%d\n",a+b); // Compute and output sum of a and b
  printf("a-b=%d\n",a-b); // Compute and output difference of a and b
  printf("a*b=%d\n",a*b); // Compute and output product of a and b
  printf("a/b=%d\n",a/b); // Compute and output quotient of a divided by b
  printf("a%%b=%d\n",a%b); // Compute and output remainder of a divided by b
  printf("average = %d\n",(a+b)/2); // output average
  return 0;
}
```

Figure 3.52: Refinement of the example program.

## Example 3.10 Time conversion

Convert input time in seconds into minutes and seconds, for example, 500 s is 8 min and 20 s.

### [Analysis]

We are asked to write a program that output corresponding minute (variable minute) and second (variable second) given time in seconds (variable time).
If time = 500, then minute = 8 and second = 20. The program is as follows.

```
#include<stdio.h>
int main(void)
{
  int time; // Define an input variable
  int minute, second;
  printf("Please input a time in integer seconds"); // Screen prompt
  scanf("%d",&time); // Obtain the time input
  minute = time/60; // Calculate minute
  second = time%60; // Calculate remaining seconds
  printf("%d minutes %d seconds", minute, second);
  return 0;
}
```

On line 6, we use printf() function to prompt users to input time value.
On line 7, we use scanf() function to obtain users' keyboard input and store it into variable time.
On line 8, we use integer division to calculate the number of minutes in time.
On line 9, we use the remainder operation to calculate the remaining seconds.
Finally, we output the desired result.

## 3.6.1.2 Increment and decrement operation

When programming, we often need to write “i = i + 1” or “i = i - 1”. C provides shorthands for these two operations as shown in Figure 3.53.

![](img/772f8aeccce60322b21dbce7b9119810_143_0.png)

> # Increment and decrement operator
> • ++ and -- is an operator are called increment and decrement operator respectively. They are unary operators.
> • Increases the operators by 1 while -- decrements the operator by 1.
> Note that operands of increment and decrement operator should be integers.

Figure 3.53: Increment and decrement operator.

The ++ operator and -- operator are called increment operator and decrement operator, respectively. They are unary operators. ++ operator adds 1 to its operand, whereas - operator subtracts 1 from its operand. Note that their operands must be integers.

Increment and decrement are not something we have experienced, so we need to be careful and follow the rules when using them. Some examples are shown in Figure 3.54 to help readers become more comfortable with these two operators.

| int x, y; | Operator | Example | Meaning | Equivalent statement |
|---|---|---|---|---|
| | ++ | y = ++x | Increase x by 1, then assign x to y | ++x; y=x; |
| | | y = x++ | Assign x to y, then increase x by 1 | y=x; x++; |
| | -- | y = --x | Decrease x by 1, then assign x to y | --x; y=x; |
| | | y = x-- | Assign x to y, then decrease x by 1 | y=x; x--; |

Figure 3.54: Increment and decrement example 1.

In the first row, y = ++x will increment x first and then assign x to y. It is equivalent to ++x; y = x.

In the second row, y = x++ means assigning and incrementing, which is equivalent to y = x; x++. Examples of - operators work in the same way.

Figure 3.55 shows two programs that differ in only one line. The program on the left does increment before assignment while the other does assignment before the increment. This difference leads to different outputs. If the operand of increment or decrement is going to be accessed by other objects in the same statement, we need to determine where to put these operators carefully.

```
int main(void)
{
    int x, y ;
    x=10 ;
    y=++x ;
    printf("%d, %d \n", x, y) ;
    return 0 ;
}
The result is
11 , 11
```

```
int main(void)
{
    int x, y ;
    x=10 ;
    y=x++ ;
    printf("%d, %d \n", x, y) ;
    return 0 ;
}
The result is
11 , 10
```

> **Conclusion 1**
> If the operand of increment or decrement is going to be accessed by other objects in the same statement, we need to carefully determine where to put these operators.

Figure 3.55: Increment and decrement example 2.

We can make outputs of these programs identical by modifying the lines that differ as shown in Figure 3.56.

```
int main(void )
{
    int x, y;
    x=10;
    ++ x ;
    y=x ;
    printf("%d, %d \n", x, y);
    return 0;
}
Result:
11 , 11
```

```
int main(void )
{
    int x, y;
    x=10;
    x++ ;
    y=x ;
    printf("%d, %d \n", x, y);
    return 0;
}
Result:
11 , 11
```

> **Conclusion 2**
> If the operand of increment or decrement forms a statement on its own, it doesn't matter where we put the operator.

Figure 3.56: Increment and decrement example 3.

As long as a statement consists of only the ++ operator and its operand (say variable x), the operator simply adds 1 to x, regardless of its position relative to x. In other words, it doesn't matter where we put increment or decrement operators if the object forms a statement on its own.

In C programming, we should use increment and decrement operators with caution. In particular, pay attention to the following issues:

- (1) A statement with too many increment or decrement operations is hardly readable. One reason for writing incomprehensible code is probably that the generated machine code is more efficient. Nevertheless, unreadable programs will only decrease programmers’ efficiency.
- (2) Different compilers generate different results. This essentially prohibits us from using too many increments or decrements in one statement.
- (3) Doing so prevents us from debugging our program.

When a debugger is running, the minimum “execution step” is one line. If multiple statements exist in a line, they are still executed in one “step.” Take x = a+++b++a as an example, the debugger will execute all four statements at once when we trace the program step by step. As a result, it is hard to examine how the value of a changes, which is exactly our purpose of debugging. If we can’t do this, then we are denied the chance of debugging.

> **Good habit in programming**
> It is recommended to include at most one increment or decrement in a line.

## 3.6.2 Overflow problems in data operations

Every type has a value range. If operation on a variable yields values outside the range, we won’t obtain the desired result.

> **Example 3.11 A problem of using unsigned number**
> Suppose we have the following variable:
> unsigned char size;
> What is the value of variable size after decrement if it initially has value 0?
> Answer: As size is unsigned char, its value can’t be negative. In this case, it will become 0xFF.

> **Example 3.12 A problem of using character**
> Character type has value range -128 to 127 in C, so the following computation is risky:
> char chr = 127;
> int sum = 200;
> chr += 1;
> // 127 is the maximum value of char,
> // so adding 1 causes overflow and yields -128 instead of 128
> sum += chr; // As a result sum becomes 328 instead of 72

> **Preventing Program Errors**
> Pay attention to edge values when using variables.
