13. How are real floating-type numbers treated in C? Real floating-type numbers in C, by default, are treated as that of type double (i.e. using double precision), so that there should be lesser loss in precision. The following piece of code on execution (using Turbo C 3.0):

```
#include<stdio.h>
main()
{
printf("%d",sizeof(7.0));
}
```

prints 8 instead of 4. This is because 7.0 is treated as double (double precision) and not as float (single precision). To make it float, write it as 7.0f.

14. The following piece of code is written to get a value from the user: main() {

```
int number;
scanf("Enter a number %d",&number);
printf("The number entered is %d",number);
}
```

Irrespective of the number that I enter, I get a garbage value. Why? This problem is because the string present inside scanf function. The scanf function cannot print a string on the screen. Therefore, Enter a number will not be printed. In addition, the entered input should exactly match the format string present inside the scanf function. Therefore, if a number say 10 is entered, it does not match with the format string and the output will be garbage. However, if Enter a number 10 is given in the input, the string in input exactly matches the format string. The number then take the value 10, and the output will be The number entered is 10.

> > The format specifiers in a format string are generic terms and get matched with any value of the corresponding type. For example, %d gets matched with 10, 20, -23 or any other integer value.

15. I have written the following piece of code keeping in mind the fact that the format string of scanf function should only consist of format specifiers. Still, I get a garbage value. Why? main() {

```
int number;
printf("Enter a number");
scanf("%d",&number);
printf("The number entered is %d",number);
}
```

The given piece of code gives a garbage value due to the erroneous use of scanf function. Since, the second argument to the scanf function is not an l-value of the variable number, it will not be able to place the entered value at the designated memory position. The rectified statement can be written as scanf("%d",&number):.

16. main() { int a,b; printf("Enter two numbers");