```
For ( x=-5; --x>=-10; )
{
}
```

Here, the decrement and conditional statements are combined in exp2.

Since decrement is a prefix, the decrement of x is carried out first. The condition is then checked in order to decide whether to continue or not. Then the loop is executed. Therefore, the first iteration will be carried out with x=-6 and the last with x=-10.

Another variation of the statement is given below:

```
for ( y=100; y++<=200; )
{
s2
}
```

Here too, exp2 and exp3 are combined. This is a post-fix notation. The following sequence is carried out: condition check, increment and execute the loop.

Therefore, the statement s2 following the for loop will be executed the first time with y=101 and finally with y=201 as well.

The for loop is a popular iteration construct not only in C but, also in other languages. Here, the initial value, the step and the final value are clear and unambiguous and simple to write. There are other loop statements also. In the next section, we will study the while loop as well.

# THE while LOOP

In a way, the while loop is a subset of the for loop. The syntax for the while loop is given below.

```
while (expression)
{ statements; }
```

This means that the statement(s), which may be single or multiple statement(s), will be executed while the expression is true. When it becomes false the execution will stop.

The while is similar to the for loop without exp1 and exp3. The for loop can be simulated or replaced with the while loop as given below.

```
exp1;
while (exp2)
{
statements
exp3;
}
```

The programmer can use while or for at his discretion. The for loop is preferred when the initialization and incrementation are simpler.

Let us look at some examples.

Let us write a program for the generation of any multiplication table.