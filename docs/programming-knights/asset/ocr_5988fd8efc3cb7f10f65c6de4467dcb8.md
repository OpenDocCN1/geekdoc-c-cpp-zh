store ten scores, ten will be our size. A reasonable name for the variable is test_scores. Here is the corresponding variable declaration:

```
int test_scores[10];
```

# How to Access a Variable within an Array

Once a variable is declared, then all of the variables within the array are ready to be used. Note that none of these variables is initialized at this point in time. Namely, any values could potentially be stored in these 10 integer variables. To access an individual one, brackets must be used and the index for that variable must be placed in the brackets. The following expression refers to the first variable in the array:

```
test_scores[0]
```

This expression can be used in any context that a typical int variable can be used. In fact, the rules that govern this type of expression are identical to the rules that govern any int variable. It can be on the left-hand side of an assignment statement or part of any arithmetic expression. For example, if we wanted to set this variable to zero, we would execute the following line of code:

```
test_scores[0] = 0;
```

The corresponding picture is as follows:

![](bbox=[0.25, 0.508, 0.7, 0.56])

Similarly, if we wanted to take the average of the first three test scores, assuming that they were already initialized, we could do something like the following:

```
double avg = (test_scores[0]+test_scores[1]+test_scores[2])/3.0;
```

# Using Loops to Operate on Arrays

Of course, it would be tedious to set each variable in the array to 0 individually:

```
test_scores[0] = 0;
test_scores[1] = 0;
test_scores[2] = 0;
etc.
```

So, typically, most programmers use loops when operating on arrays. The following loop would set each variable in the array above to zero:

```
int i;
for (i=0; i<10; i++)
    test_scores[i] = 0;
```