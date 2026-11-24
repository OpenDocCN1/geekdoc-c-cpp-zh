| Line | PE 3-14.c | Output window |
|---|---|---|
| 9 | while(<cn) | |
| 10 | { | |
| 11 | sum=sum + 1/(float); | |
| 12 | i++; | |
| 13 | } | |
| 14 | printf("Sum of series is %f",sum); | |
| 15 | } | |

# Program 15 | Making use of sine series, evaluate the value of sin(x), where x is in radians

According to sine series: sin(x) = x - x^3/3! - x^5/5! - x^7/7! + ... x^n/n!

| Line | PE 3-15.c | Output window |
|---|---|---|
| 1 | //Evaluate sin(x) | Enter the value of x in radians 3.14 |
| 2 | #include<stdio.h> | Enter the power of end term 25 |
| 3 | main() | Sin of 3.14 is 0.0016393 |
| 4 | { | |
| 5 | int i,n; | |
| 6 | float sum, term, x; | |
| 7 | printf("Enter the value of x in radians\n"); | |
| 8 | scanf("%f",&x); | |
| 9 | printf("Enter the power of end term\n"); | |
| 10 | scanf("%d",&n); | |
| 11 | sum=0; | |
| 12 | term=x; | |
| 13 | i=1; | |
| 14 | while(<cn) | |
| 15 | { | |
| 16 | sum=sum + term; | |
| 17 | term=(term*x*x*-1)/((i+1)*(i+2)); | |
| 18 | i=i+2; | |
| 19 | } | |
| 20 | printf("Sin of %f is %f",x,sum); | |
| 21 | } | |

# Program 16 | Reverse, add and check for palindrome

Problem statement: Take a number, reverse its digits and add the reverse to the original. If the sum is not a palindrome, repeat the procedure with the sum until the result is a palindrome. Write a program that takes a number and gives the resulting palindrome and the number of additions it took to find it.

Test case:

354       807       1515
+ 453     + 708     + 5151
807       1515      6666

Result: Palindrome is 6666 and the number of additions to find it is 3.