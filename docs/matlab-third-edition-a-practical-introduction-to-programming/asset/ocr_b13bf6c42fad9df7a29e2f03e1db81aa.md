As an example of a conditional loop, we will write a function that will find the first **factorial** that is greater than the input argument **high**. For an integer n, the factorial of n, written as n!, is defined as n! = 1 * 2 * 3 * 4 * ... * n. To calculate the factorial, a **for** loop would be used. However, in this case, we do not know the value of n, so we have to keep calculating the next factorial until a level is reached, which means using a **while** loop.

The basic algorithm is to have two variables: one that iterates through the values 1,2,3, and so on; and one that stores the factorial of the iterator at each step. We start with 1 and 1 factorial, which is 1. Then, we check the factorial. If it is not greater than **high**, the iterator variable will then increment to 2 and find its factorial (2). If this is not greater than **high**, the iterator will then increment to 3 and the function will find its factorial (6). This continues until we get to the first factorial that is greater than **high**.

So, the process of incrementing a variable and finding its factorial is repeated until we get to the first value greater than **high**. This is implemented using a **while** loop:

```
factgthigh.m
function facgt = factgthigh(high)
% factgthigh returns the first factorial > input
%% Format: factgthigh(inputInteger)
i=0;
fac=1;
while fac < high
    i=i+1;
    fac = fac * i;
end
facgt = fac;
end
```

An example of calling the function, passing 5000 for the value of the input argument **high**, follows:

```
>> factgthigh(5000)
ans =
    5040
```

The iterator variable **i** is initialized to 0, and the running product variable **fac**, which will store the factorial of each value of **i** is initialized to 1. The first time the **while** loop is executed, the condition is **true**: 1 is less than or equal to 5000. So, the action of the loop is executed, which is to increment **i** to 1 and **fac** becomes 1 (1 * 1).

After the execution of the action of the loop, the condition is evaluated again. As it will still be **true**, the action is executed: **i** is incremented to 2 and **fac** will