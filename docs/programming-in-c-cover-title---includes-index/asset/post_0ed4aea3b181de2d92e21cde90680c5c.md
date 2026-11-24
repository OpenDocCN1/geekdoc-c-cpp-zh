
main()
{
    int i,j;
    for(i=1;i<=3;i++)
    {
        for(j=1;j<=3;j++)
        {
            break;
            printf("This will not get printed");
        }
        printf("This will be executed twice as it is inside outer loop\n");
    }
}

The break statement only terminates the inner for loop. The printf statement in the outer for loop executes normally. The above piece of code on execution outputs:
This will be executed twice as it is inside outer loop
This will be executed twice as it is inside outer loop

## 28. What are entry-controlled and exit-controlled loops?

In entry-controlled loops, condition is checked before the execution of body of the loop. The for loop and while loop are examples of entry-controlled loops. In exit-controlled loops, the condition is checked after the execution of body of the loop, do-while is an example of an exit-controlled loop. In entry-controlled loops, if the condition is initially false, the body of the loop will not be executed. However, in exit-controlled loops, even if the condition is initially false, the body of the loop will be executed once. Consider the following piece of code:

```
main()
{
    int i=2;
    do
    {
        printf("Condition is false, but this will be printed");
    }while(0);
}
```

The condition of a do-while loop is initially false; even then "Condition is false, but this will be printed" is the output. This indicates that the body of the exit-controlled loop gets executed once, even if the condition of the loop is initially false.

## 29. What are counter-controlled and sentinel-controlled loops?

Counter-controlled looping is a form of looping in which the number of times the loop will execute is known in advance. The counter-controlled loop starts with the initial value of the loop counter and terminates when the final value of the loop counter is reached. Since a counter-controlled loop iterates a fixed number of times, it is also known as a definite repetition loop. In sentinel-controlled looping, the number of times the loop will execute is not known beforehand. The execution or termination of the loop depends upon a special value called the sentinel value. If the sentinel value is true, the loop body gets executed else not. Since the number of times the loop will iterate is not known in advance, this type of loop is also known as an indefinite repetition loop.

## 30. What are the three main ingredients of counter-controlled looping?

Three main ingredients of counter-controlled looping are:

- 1. Initialization of the loop counter.
- 2. A condition determining whether the loop body should be executed or not.
- 3. An expression that manipulates the value of the loop counter so that the condition in Step 2 eventually becomes false and the loop terminates.

## 31. For every usage of a for loop, we can write an equivalent while loop. So, when should one prefer to use a for loop and when should a while loop be preferred?

A while loop should be preferred over a for loop when the number of iterations to be performed is not known in advance. The termination of the while loop is based on the occurrence of some particular condition, i.e. a specific sentinel value. The usage of a for loop should be preferred when the number of iterations to be performed is known beforehand. In short, a while loop is preferred for sentinel-controlled looping and a for loop is preferred for counter-controlled looping.

## 32. Why does the following piece of code on compilation give a compilation error?

```
main()
{
int i=2;
while((i<=10))
{
printf("The value of i is %d");
if(i==5)
break;
}
}
```

The given piece of code gives a compilation error due to the fact that the break statement can appear only in or as a switch body or a loop body. Here, the break statement does not appear inside the body of the while loop. The body of the while loop consists of a null statement. To rectify the given code, remove the semicolon present at the end of the while header.

## 33. I want to terminate the nearest enclosing loop. Which construct in C provides me this functionality?

To terminate the nearest enclosing loop, a break statement can be used. This can be seen by executing the following piece of code:

```
main()
{
int i,j;
for(i=0;i<2;i++)
{
for(j=0;j<5;j++)
{
if(i==0 || j==0)
break;
printf("This will be printed only once\n");
}
}
printf("This will be printed two times\n");
}
```

## 34. I want to terminate the current iteration of the nearest enclosing loop. Which construct in C provides me this functionality?

To terminate the current iteration of the nearest enclosing loop, a continue statement can be used. This can be seen by executing the following piece of code:

```
main()
{
int i,j;
for(i=0;i<2;i++)
{
for(j=0;j<5;j++)
{
if(i==0 || j==0)
continue;
printf("This will be printed only once\n");
}
printf("This will be printed two times\n");
}
}
```

## 35. The syntactic form of a for loop is as follows:

```
for(expression1,expression2,expression3,) statement
```

What is the order in which expression1, expression2, expression3, and statement get evaluated?

The order in which the expressions are evaluated:

- 1. expression1 is evaluated before the first evaluation of the controlling expression expression2. expression1 is evaluated only once.
- 2. expression2 is the controlling expression and is evaluated every time before the execution of the loop body. If expression2 evaluates to true, the loop (i.e. statement) body will be executed otherwise the control will come out of the loop.
- 3. expression3 is evaluated after the execution of the loop body.

## Code Snippets

Determine the output of the following code snippets. Assume that the inclusion of the required header files has been made and there is no prototyping error due to them.

```
36. int a=10,b=20;c;
c=a=b;
main()
{
printf("Value of c is %d",c);
}
```

```
37. main()
{
int a=10,b=20;c;
c=a=2*b;
printf("The value of c is %d",c);
}
```

```
38. main()
{
int a=10,b=20;
if(a==b)
printf("a=10 b=20");
printf("a and b are not equal");
}
```

```
39. main()
{
 int a=10,b=20;
 if(a=b)
 {
 printf("a=10, b=20");
 printf("a and b are not equal");
 }
}
```

```
40. main()
{
 int a=10,b=20;
 if(a=b)
 printf("a and b are equal");
 else
 printf("a and b are not equal");
}
```

```
41. main()
{
 int a=10,b=20;
 if(a=b);
 printf("a and b are equal");
 else
 printf("a and b are not equal");
}
```

```
42. main()
{
 int a=10,b=10;
 if(a=b)
 printf("a and b are equal\n");
 else
 printf("a and b are not equal\n");
}
```

```
43. main()
{
 if()
 printf("This will always get executed");
 else
 printf("This will never get executed");
}
```

```
44. main()
{
 if(printf("Hello"))
 printf("Students");
}
```

```
45. main()
{
    int a=10,b=20;
    if(a==10)
    if(b==10)
    printf("Value of a and b is 10");
    else
    printf("Value of a is 10 and b is something else");
}
```

```
46. main()
{
    int a=10,b=20;
    if(a==10)
    {
    if(b==10)
    printf("Value of a and b is 10");
    }
    else
    printf("Value of a is 10 and b is something else");
}
```

```
47. main()
{
    int expr=0;
    switch(expr)
    printf("This is valid but will not get executed");
}
```

```
48. main()
{
    int expr=0;
    switch(expr);
    printf("Tell whether this will get executed or not");
}
```

```
49. main()
{
    float expr=2.0;
    switch(expr)
    {
    case 1: printf("One");
    case 2: printf("Two");
    default: printf("Default");
    }
}
```

```
50. main()
{
    int expr=2,j=1;
    switch(expr)
    {
    case j:
    printf("This is case 1");
    case 2:
    printf("This is case 2");
    default:
    printf("This is default case");
    }
}
```

```
51. main()
{
 char ch='A';
 switch(ch)
 {
 case 'A':
 printf("Case label is A");
 case 'B':
 printf("Case label is B");
 }
}
```

```
52. main()
{
 int expr=1;
 switch(expr)
 {
 case 1: printf("One\n");
 case 2: printf("Two\n");
 default: printf("Three\n");
 }
}
```

```
53. main()
{
 int expr=1;
 switch(expr)
 {
 case 1: printf("One\n");
 break;
 case 2:
 printf("Two\n");
 break;
 default: printf("Three\n");
 }
}
```

```
54. main()
{
 int expr=3;
 switch(expr)
 {
 default: printf("Three\n");
 }
}
