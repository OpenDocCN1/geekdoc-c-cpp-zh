```
120 is evenly divisible by 3
123 is evenly divisible by 3
126 is evenly divisible by 3
129 is evenly divisible by 3
132 is evenly divisible by 3
135 is evenly divisible by 3
138 is evenly divisible by 3
141 is evenly divisible by 3
144 is evenly divisible by 3
147 is evenly divisible by 3
```

We can use this technique in future programs. Assume that we want to find all the numbers evenly divisible by 3 from 1 to 100:

We have to define LOW as 1 and UPPER as 1000. Assuming that later on we want to find the numbers evenly divisible by 7, we would have to again rewrite the program. But this can be avoided by defining the DIVISOR as 7 and substituting within the condition (number % DIVISOR == 0). In this way, we can write a program to find the numbers evenly divisible by any number in any range.

**Exercise 2:** Based on the above explanation, write a program to find the numbers in any range which are divisible by any divisor such as 11.

# Other forms of the for loop.

The for loops can be nested as given below.

```
for (i=1; i<=10; i++)
{
   for (j=1; j<=5; j++)
   {
      for (k=1; k<=2; k++)
      {
         s1
      }
   }
}
```

the statement s1 will be executed as given below

first time i=1, j=1, k=1
second time i=1, j=1, k=2
third time i=1, j=2, k=1
i=1, j=2, k=2
i=1, j=3, k=1
i=1, j=3, k=2 and so on and
lastly i=10, j=5, k=2
s1 will be executed 2*5*10 = 100 times.

Any level of nesting is acceptable, but the higher the level of nesting, the more easy it will be to commit mistakes and more difficult to understand the program.

Let us look at some more examples of for loops.