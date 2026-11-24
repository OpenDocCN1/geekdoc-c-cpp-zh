
{
int i;
for(i=0;i<=4;i++)
{
printf("%d ",i);
}
return 0;
}

OUTPUT

```
0 1 2 3 4
```

### Example 32:

```
#include <stdio.h>
int main()
{
int i,j,k;
for(i=0,j=0,k=0;i<4,j<8,k<10;i++)
{
printf("%d %d %d\n",i,j,k);
j+=2;
k+=3;
}
return 0;
}
```

OUTPUT

```
0 0 0
1 2 3
2 4 6
3 6 9
4 8 12
```

### Expression 3:

- 1. Expression 3 is used to update the loop variable.
- 2. We can update more than one variable at the same time.
- 3. Expression 3 is optional.

### Example 33:

```
#include<stdio.h>
int main ()
{
int i=0,j=2;
for(i= 0;i<5;i++, j=j+2)
{
printf("%d %d\n",i,j);
}
return 0;
}
```

### Output

0 2
1 4
2 6
3 8
4 10

### Example 34:

```
#include<stdio.h>
int main ()
{
int i=0,j=2;
for(i= 0;i<5;i++, j<<=2)
{
printf("%d %d\n",i,j);
}
return 0;
}
```

### OUTPUT

0 2
1 8
2 32
3 128
4 512

### 2.3.4.3.2 Infinite for loop in C

To make a for loop infinite, we need not give any expression in the syntax. Instead of that, we need to provide two semicolons to validate the syntax of the for loop. This will work as an infinite for loop.

### Example for infinite loop

```
#include<stdio.h>
void main ()
{
for(;;)
{
printf("welcome to SBCE");
}
}
```

If you run this program, you will see above statement running infinite times.

## 2.3.5 Break and Continue statements

### 2.3.5.1 C break

The break statement ends the loop immediately when it is encountered.

### Its syntax is:

```
break;
```

The break statement is almost always used with if...else statement inside the loop.

### How break statement works?

![](img/0a230e3fcb691813838968ca88d5cd25_105_0.png)

### Example 35: break statement

```
// Program to calculate the sum of numbers (10 numbers max)
// If a negative number is entered, then loop terminates
#include <stdio.h>
int main()
{
    int i;
    double number, sum = 0.0;
    for (i = 1; i <= 10; ++i) {
        printf("Enter n%d: ", i);
        scanf("%lf", &number);
        // if the user enters a negative number, break the loop
        if (number < 0.0) {
            break;
        }
        sum += number; // sum = sum + number;
    }
    printf("Sum = %.2lf", sum);
    return 0;
}
```

### OUTPUT

```
Enter n1: 2.4
Enter n2: 4.5
Enter n3: 3.4
Enter n4: -3
Sum = 10.30
```

### 2.3.5.2 C Continue

The continue statement skips the current iteration of the loop and continues with the next iteration.

Its syntax is:

```
continue;
```

The continue statement is almost always used with the if...else statement.

### How continue statement works?

![](img/0a230e3fcb691813838968ca88d5cd25_107_0.png)

### Example 36: continue statement

```
//Program to calculate the sum of numbers (10 numbers max)
//If a negative number is entered, it's not added to the result
#include <stdio.h>
int main() {
   int i;
   double number, sum = 0.0;
   for (i = 1; i <= 10; i++) {
      printf("Enter a n%d: ", i);
      scanf("%lf", &number);
      if (number < 0.0) {
         continue;
      }
      sum += number; // sum = sum + number;
   }
   printf("Sum = %.2lf", sum);
   return 0;
}
```

### OUTPUT

```
Enter n1: 1.1
Enter n2: 2.2
Enter n3: 5.5
Enter n4: 4.4
Enter n5: -3.4
Enter n6: -45.5
Enter n7: 34.5
Enter n8: 44.2
Enter n9: -1000
Enter n10: 12
Sum = 59.70
```

## 2.3.6 Simple C programs

### 1) C program to find largest among two numbers using ternary operator.

```
#include <stdio.h>
int main()
{
int m = 10,n = 20;
(m > n) ? printf("m is greater than n that is %d > %d",m, n)
: printf("n is greater than m that is %d > %d",n, m);
return 0;
}
```

### OUTPUT

```
n is greater than m that is 20 > 10
```

### 2) C program to demonstrate how a conditional operator is used to assign the value to a variable.

```
#include <stdio.h>
int main()
{
int a=5,b; // variable declaration
b=((a==5)?(3):(2)); // conditional operator
printf("The value of 'b' variable is : %d",b);
return 0;
}
```

### OUTPUT

The value of 'b' variable is : 3

### 3) C program to swap two numbers.

```
#include<stdio.h>
int main()
{
int firstnum, secondnum, temp;
printf("Enter first number. ");
scanf("%d",&firstnum);
printf("Enter second number. ");
scanf("%d",&secondnum);
printf("Before swapping \n");
printf("First number: %d \n", firstnum);
printf("Second number: %d \n", secondnum);
temp = firstnum;
firstnum = secondnum;
secondnum = temp;
printf("After swapping \n");
printf("First number: %d \n", firstnum);
printf("Second number: %d \n", secondnum);
return 0;
}
```

### OUTPUT

```
Enter first number: 23
Enter second number: 34
Before swapping
First number: 23
Second number: 34
After swapping
First number: 34
Second number: 23
```

### 4) C program to determine whether a number lies between the ranges 1 to 10, or 10 to 20.

```
#include <stdio.h>
int main()
{
 int n;
 printf("Enter a digit between 1 to 10: ");
 scanf("%d",&n);
 if((n>0) && (n<=10))
 {
 printf(" Given number is in between 0 and 10");
 }
 else if((n>10) && (n<=20))
 {
 printf("Given number is in between 10 and 20");
 }
 else
 {
 printf("Please enter a number in the given range");
 }
 return 0;
}
```

### OUTPUT

Enter a digit between 1 to 10: 5
Given number is in between 0 and 10

### 5) Program to Check whether a given alphabet is Vowel or consonant

```
#include <stdio.h>
int main() {
 char c;
 int lowercase_vowel, uppercase_vowel;
 printf("Enter an alphabet: ");
 scanf("%c",&c);
 lowercase_vowel = (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u');
 uppercase_vowel = (c == 'A' || c == 'E' || c == 'I' || c == 'O' || c == 'U');
if (lowercase_vowel || uppercase_vowel)
    printf("%c is a vowel.", c);
else
    printf("%c is a consonant.", c);
return 0;
}
```

### OUTPUT

```
Enter an alphabet: I
I is a vowel
Enter an alphabet: a
a is a vowel
```

### 6) C program to reverse an Integer

```
#include <stdio.h>
int main() {
int n, rev = 0, remainder;
printf("Enter an integer: ");
scanf("%d", &n);
while (n != 0) {
remainder = n % 10;
rev = rev * 10 + remainder;
n /= 10;
}
printf("Reversed number = %d", rev);
return 0;
}
```

### OUTPUT

```
Enter an integer: 234
Reversed number = 432
```

### 7) Check whether a given number is Strong or not

![](img/0a230e3fcb691813838968ca88d5cd25_111_0.png)

```
#include <stdio.h>
int main()
{
int num,r,sum=0;
printf("Enter a number: ");
scanf("%d",&num);
int k=num;
while(k!=0)
{
r=k%10;
int fact=1;
for(int i=1;i<=r;i++)
{
fact=fact*i;
}
k=k/10;
sum=sum+fact;
}
if(sum==num)
{
printf("\nNumber is a strong");
}
else
{
printf("\nNumber is not a strong");
}
return 0;
}
```

### OUTPUT

```
Enter a number: 145
Number is a strong
Enter a number: 167
Number is not a strong
```

### 8) Check Strong numbers between two input numbers

```
#include <stdio.h>
int main()
{
 int num1,num2,r,sum=0;
 printf("Enter First number: ");
 scanf("%d",&num1);
 printf("Enter Last number: ");
 scanf("%d",&num2);
 for(int j=num1;j<=num2;j++)
 {
 int k=j;
 while(k!=0)
 {
 r=k%10;
 int fact=1;
 for(int i=1;i<=r;i++)
 {
 fact=fact*i;
 }
 k=k/10;
 sum=sum+fact;
 }
 if(sum==j)
 {
 printf("%d ",j);
 }
 sum=0;
 }
 return 0;
}
```

### OUTPUT

```
Enter First number: 1
Enter Last number: 1000
1 2 145
```

THIS PAGE IS INTENTIONALLY LEFT BLANK

| | Arrays and strings |
|---|---|
| 3.1 | Arrays Declaration and Initialization, 1-Dimensional Array, 2-Dimensional Array |
| 3.2 | String processing: In built String handling functions (strlen, strcpy, strcat and strcmp, puts, gets) |
| 3.3 | Linear search program, bubble sort program, simple programs covering arrays and strings |

## 3.1 Arrays Declaration and Initialization

What is an array in C?

- * An array is defined as the collection of similar type of data items stored at contiguous memory locations.
- * Arrays are the derived data type in C programming language which can store the primitive type of data such as int, char, double, float, etc.
- * Arrays also has the capability to store the collection of derived data types, such as pointers, structure, etc.
- * The array is the simplest data structure where each data element can be randomly accessed by using its index number.

![](img/0a230e3fcb691813838968ca88d5cd25_115_0.png)

### Properties of Array

The array contains the following properties.

- * Each element of an array is of same data type and carries the same size, i.e., int = 4 bytes.
