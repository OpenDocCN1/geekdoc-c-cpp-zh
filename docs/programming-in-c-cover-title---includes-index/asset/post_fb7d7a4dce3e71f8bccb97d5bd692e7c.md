
In all the three cases, division is carried out between an int value and a float value. Thus, mixed mode arithmetic is applicable instead of integer arithmetic and the result of computation turns out to be a float value. By using any one of the above three ways, average is 18666667 gets printed.

### 5. The output of the following piece of code turns out to be 81 instead of the expected output 300. Why does this happen? Suggest possible ways to rectify this problem.

```c
main()
{
    int a=100,b=300,c;
    c=a*b/300;
    printf("The value that c gets is %d", c);
}
```

The expression c=a*b/300 contains three operators, namely assignment operator, multiplication operator and division operator. Multiplication and division operators have the same precedence. The assignment operator has a lesser precedence than these operators. Therefore, multiplication and division operators will be evaluated prior to the assignment operator. Being left-to-right associative, multiplication and division operators will be carried out first as the multiplication operator appears towards the left. When 100 and 300 (i.e. both integers) get multiplied, the result turns out to be 30000, which exceeds the range of integer data type. Since the value exceeds the range, wrap around will occur and 30000 will be mapped to 30000-65536 = 24464. Now, this number is divided by 300 to give 81 as the result. Therefore, this problem occurs due to overflow and wrap-around effect.

In order to avoid this problem, we should prevent this overflow and wrap around. This can be done by using range of long integer type instead of integer type. The following alternatives will solve the problem:

- 1. c=(long)a*b/300;
- 2. c=a*(long)b/300;

Now, long integer and integer gets multiplied and the result turns out to be a long integer. 30000 is well within the range of long integer type; hence no overflow occurs.

It is very important to note that the following ways do not solve the problem:

- 1. c=(long)(a*b)/300;
- 2. c=a*b/(long)300;
- 3. c=a*b/300l;

This happens because type casting does not prevent overflow in the above-mentioned statements. In 1, first a and b are multiplied. At this stage, overflow occurs and the value becomes 24464. Therefore, there is no benefit now in type-casting it to a long integer. A similar reason applies for 2 and 3.

### 6. Why does an assignment operator fail on constants, i.e. why cannot constants be placed on the left side of an assignment operator?

Assignment operator fails on constants because the assignment operator on its left side expects an operand that has a modifiable l-value. Constants do not have a modifiable l-value and thus cannot be placed on the left side of the assignment operator. If a constant is placed on the left side of the assignment operator, the compiler shows 'L-value required' error.

### 7. A programmer wants to find the exponent of a number. He has written the following piece of code:

```c
main()
{
    int x=0,y=2,result;
    result=x^y;
    printf("The result of exponent operation is %d", result);
}
```

Does the above-mentioned piece of code produce the intended result?

No, the mentioned piece of code does not produce the correct result. There is no operator in C to find the exponent of a number. The ^ operator is a bitwise XOR operator. Hence, the mentioned piece of code finds 'x bitwise-XOR y' instead of 'x exponent y'.

### 8. I have read that 'Every statement in C is terminated with a semicolon'. The line number 1 in the given piece of code is terminated with a comma instead of a semicolon. Will this piece of code work? If yes, what would its output be?

```c
main()
{
printf("Hello"), //<-line 1
printf("Readers..."); //<-line 2
}
```

As new line characters and comments are ignored during the translation phase by the compiler, the given piece of code:

```c
main()
{
printf("Hello"), //<-line 1
printf("Readers..."); //<-line 2
}
```

will be interpreted as

```c
main()
{
printf("Hello"), printf("Readers...");
}
```

The interpreted code has only one statement that consists of two comma-separated expressions, i.e. printf("Hello") and printf("Readers..."). As the operands of the comma operator are evaluated in left-to-right order, printf("Hello") is evaluated first followed by printf("Readers..."). Hence, the output of the code would be HelloReaders...

### 9. From the previous question, I have inferred that semicolons separating two printf functions can be replaced by commas. Is my inference correct?

No. Consider the following piece of code:

```c
main()
{
printf("Hello"); printf("Readers...");
}
```

The given piece of code on execution prints HelloReaders... If the semicolons appearing between the printf functions are replaced by commas, the given code becomes

```c
main()
{
printf("Hello"), printf("Readers...");
}
```

The resultant code on compilation gives 'Expression syntax error'. This error is due to the fact that two comma operators cannot appear consecutively. There must be an operand in between them. Hence, the drawn inference is not correct.

### 10. What will the output of the following code segment be?

```c
main()
{
   int a=10,b=20;
   printf("%d %d\n",a,b);
   a=a/b;
   b=a/b;
   a=a/b;
   printf("%d %d\n",a,b);
   a=a*b;
   b=a/b;
   a=a/b;
   printf("%d %d\n",a,b);
   a=a^b;
   b=a^b;
   a=a^b;
   printf("%d %d\n",a,b);
}
```

The code provides three different ways to swap the contents of two variables without using a temporary variable.

- Initially, a=10, b=20. On execution of statements:
- a=a/b; //a will become 20
- b=a/b; //b will become 10
- a=a/b; //a will become 20
- Values are swapped.
- a=a/b; //a will become 30
- b=a/b; //b will become 20
- a=a/b; //a will become 10
- Values are swapped again.
- a=a/b; //a will become 30
- b=a/b; //b will become 10
- a=a/b; //a will become 20
- Values are swapped again.

Hence, the output of the code would be:

```
10 20
20 10
20 20
20 10
```

## Code Snippets

Determine the output of the following code snippets. Assume that the inclusion of the required header files has been made and there is no prototyping error due to them.

### 11.
```c
main()
{
   int a;
   a=2^3*4%5-3/2&6;
   printf("%d",a);
}
```

### 12.
```c
main()
{
printf("%d %d %d %d",5/-8,5/8,-5/-8,-5/8);
}
```

### 13.
```c
main()
{
printf("%d %d %d %d",8%5,-8%5,8%-5,-8%-5);
}
```

### 14.
```c
main()
{
int a=2,b;
printf("%d %d ",b=a=b);
}
```

### 15.
```c
main()
{
int a=23,b=12,c=10,d;
d=c-=b=a;
printf("%d %d %d %d ",a,b,c,d);
}
```

### 16.
```c
main()
{
int a=23,b=12,c=10,d;
d=c-=b+=a;
printf("%d %d %d %d ",a,b,c,d);
}
```

### 17.
```c
main()
{
int a=2,b=3,c=1,d;
d=a=b=c;
printf("%d ",d);
}
```

### 18.
```c
main()
{
int a=3,b=2,c=1,d;
d=a<=b<c;
printf("%d ",d);
}
```

### 19.
```c
main()
{
int a=10,b=20,c=30;
c==a=b;
printf("%d %d %d ",a,b,c);
}
```

### 20.
```c
main()
{
int a=10,b=20,c=30;
c==a==b;
printf("%d %d %d",a,b,c);
}
```

### 21.
```c
main()
{
int a=10,b=20,c=30;
c==a==b;
printf("%d %d %d",a,b,c);
}
```

### 22.
```c
main()
{
int a=012,b=034;
int x=0x12,y=0x34;
int c,d,u,v;
c=a&b;
d=a|b;
u=x^y;
v=x|y;
printf("%d %d %d %d",c,d,u,v);
}
```

### 23.
```c
main()
{
int a=012,b=034;
int x=0x12,y=0x34;
int c,d,u,v;
c=a&&b;
d=a||b;
u=x&&y;
v=x||y;
printf("%d %d %d %d",c,d,u,v);
}
```

### 24.
```c
main()
{
int c=10,d,e;
d-=c;
e-=c;
printf("%d %d",d,e);
}
```

### 25.
```c
main()
{
int c=-4,d=4;
printf("%d %d %d %d",-c,-c,d,-c,-d,-d);
}
```

### 26.
```c
main()
{
int i=0;
printf("%d",j+++i++);
}
```

### 27.
```c
main()
{
int i=10,j;
j=i++++;
printf("%d %d",i,j);
}
```

### 28.
```c
main()
{
int i=10,j=11,k,l;
k=i++j;
l=i++++j;
printf("%d %d",i,l);
}
```

### 29.
```c
main()
{
int i=10,j=11,k,l;
k=i++j;
l=i++++j;
printf("%d %d",i,l);
}
```

### 30.
```c
main()
{
int i=10,j=11,k,l;
k=i++j;
l=i++++j;
printf("%d %d",i,l);
}
```

### 31.
```c
main()
{
int x=20,y=35;
x=y++ + x++;
y=++y + ++x;
printf("%d %d",x,y);
}
```

### 32.
```c
main()
{
int i=100,j=20;
i+=j;
printf("%d %d",i,j);
}
```

### 33.
```c
main()
{
int a=10,b;
a=576+100; b=200;
printf("%d %d",b);
}
