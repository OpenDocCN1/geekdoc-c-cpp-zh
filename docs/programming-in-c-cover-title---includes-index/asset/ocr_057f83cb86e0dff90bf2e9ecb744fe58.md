Suppose a=2, b=1 and c=5, in a&c (i.e. 2&5), 24 is false, i.e. 0. Therefore, the expression becomes 0|5. 0|5 is true, i.e. 1; hence, the output will be ‘b lies between a and c’, which is wrong.

Instead of writing a&b|c, the expression should be written as a&&b&&c. The correct code is:

```
```c
printf("b lies between a and c");
else
printf("b is an outlier");
```
```

In the expression a&&b&&c (i.e. 2&&1&&5), 24 is false. Therefore, the entire expression evaluates to false and the output is ‘b is an outlier’.

# 3. A programmer wants to find the average of three numbers. He has written the following piece of code in C:

```
```c
main()
{
int a=10,b=12,c=13, average;
average=a+b+c/3;
printf("Average is %d",average);
}
```
```

Does the mentioned piece of code produce the correct result as intended? If no, why? No, the code does not produce the intended result due to the following reasons:

+   1. The division operator has a higher precedence than the addition operator. Hence, the expression average=a+b+c/3 is interpreted as average=a+(b/c) instead of being interpreted as average=(a+b+c)/3.

+   2. The type of the variable average is taken as int instead of float.

# 4. If the code in the previous question is rectified and rewritten as

```
```c
main()
{
int a=10,b=12,c=13;
float average;
average=(a+b+c)/3;
printf("Average is %f",average);
}
```
```

does this code produce the correct result? If no, why? Rewrite the code, so that it produces the correct result:

Still the code will not produce the correct result. This is due to the fact that in the expression average=(a+b+c)/3, the sub-expression a+b+c will be evaluated first and then it is divided by 3. 10+12+13 turns out to be 35, 35/3 gives 11. (As both 35 and 3 are integers, integer mode arithmetic is applicable. In this mode, the result of evaluation of binary arithmetic operator is an integer). Now, it is assigned to a float variable. Before assigning an integer value to a float variable, the integer value gets promoted to (i.e. converted into float). Thus, it will get promoted to 11.0. Therefore, the average value that gets printed is 11.000000 instead of 11.666667.

The reason behind this problem is the application of integer arithmetic instead of floating point arithmetic. We must do something so that floating point arithmetic or mixed mode arithmetic is applied. To make this happen, any one of the below-mentioned ways can be adopted:

+   1. average=(a+b+c)/3.0; //Implicit-type conversion
+   2. average=(float)(a+b+c)/3; //Explicit-type conversion
+   3. average=(a+b+c)/(float)3; //Explicit-type conversion