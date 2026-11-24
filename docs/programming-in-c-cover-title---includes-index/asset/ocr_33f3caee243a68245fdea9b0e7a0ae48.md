# Program 2 | Check whether a given year is leap or not

A year is a leap year, if:

+   • It is divisible by 4 but not by 100, or

+   • It is divisible by 400.

| Line | PE 3-2.c | Output window |
|---|---|---|
| 1 | //Leap year | Enter the year 2004 |
| 2 | #include<stdio.h> | 2004 is a leap year |
| 3 | | |
| 4 | main() | |
| 5 | { | |
| 6 | int year; | |
| 7 | printf("Enter the year\n"); | |
| 8 | scanf("%d",&year); | |
| 9 | if(((year%4==0) && (year%100!=0)) || (year%400==0)) | |
| 10 | printf("%d is a leap year", year); | |
| 11 | else | |
| 12 | { | |

# Program 3 | Calculate the roots of a quadratic equation

The roots of a quadratic equation \( ax^2 + bx + c = 0 \) can be obtained by using the expression \( x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} \), where \( b^2 - 4ac \) is called discriminant.

If \( b^2 - 4ac > 0 \), the roots are real and unequal.

If \( b^2 - 4ac = 0 \), the roots are real and equal, i.e. \( x = \frac{-b}{2a} \).

If \( b^2 - 4ac < 0 \), the roots are imaginary, i.e. \( x = \frac{-b}{2a} \pm \sqrt{\frac{b^2 - 4ac}{2a}} \, i \).

| Line | PE 3-3.c | Output window |
|---|---|---|
| 1 | //Roots of a quadratic equation | Enter the coefficients a,b and c 14 3 |
| 2 | #include<stdio.h> | Roots are real and unequal |
| 3 | #include<math.h> | Roots are: -1.000000 -3.000000 |
| 4 | main() | |
| 5 | { | |
| 6 | int a, b, c, d; | |
| 7 | float r1,r2; | |
| 8 | int num; | |
| 9 | printf("Enter the coefficients a, b and c\n"); | |
| 10 | scanf("%d %d %d", &a, &b, &c); | |
| 11 | d=b*b-4*a*c; | |
| 12 | if(d>0) | |
| 13 | { | |
| 14 | r1=(-b+sqrt(d))/(2*a); | |
| 15 | r2=(-b-sqrt(d))/(2*a); | |
| 16 | printf("Roots are real and unequal\n"); | |