subtraction until the dividend is smaller than the divisor and the remaining part is called the remainder. Using the remainder operation can simplify algorithms as well.

However, writing arithmetic expressions in C is different from writing them in mathematics as shown in Figure 3.50. In particular, the multiplication operator cannot be omitted and we can use parentheses to override precedence.

| Mathematical expressions | Expressions | Notes |
|---|---|---|
| a-b-c | a*b-c | |
| 1/x^2 | 1/(x**x) | Multiplication operator can't be omitted<br>Use parentheses to override precedence |
| a±6 | (a+6)/(c+d) | |
| c+d | | |
| b^2-4ac=0 | b*b-4*a*c | |

Figure 3.50: Mathematical expressions and C expressions.

**Example 3.9 Example of arithmetic operations**
Define two integers a and b, with initial values 7 and 3, respectively. Output sum, difference, product, quotient, remainder, and mean of them onto the screen.

**[Analysis]**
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