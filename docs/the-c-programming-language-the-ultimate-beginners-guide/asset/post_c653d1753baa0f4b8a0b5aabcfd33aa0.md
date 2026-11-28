
case, the program doesn't seem to behave properly. Address the issue by adjusting the case statements to account for both upper and lowercase input.

Edit the source code to add duplicate case statements for the lower case letters like so:

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      char a;
6
7      puts("Vacation options: ");
8      puts("A - Airfare");
9      puts("B - Hotel");
10     puts("C - Rental Car");
11     scanf("%c", &a);
12
13     switch(a)
14     {
15         case 'A':
16             puts("You have selected the airfare");
17             break;
18         case 'a':
19             puts("You have selected the airfare");
20             break;
21         case 'B':
22             puts("You have selected Hotel");
23             break;
24         case 'b':
25             puts("You have selected Hotel");
26             break;
27         case 'C':
28             puts("You have selected Rental Car");
29             break;
30         case 'c':
31             puts("You have selected Rental Car");
32             break;
33         default:
34             puts("That is an invalid choice");
35     }
36     return(0);
37 }
38
39
40
```

Save the changes and then build and run the code. Now the evaluation should work for both upper and lower case letters. As you can see, the number of lines of code is significantly increased. Here's another way to write the code so that it'll accept both upper and lower case letters, and lessen the number of lines of code a little bit.

```c
#include <stdio.h>

int main()
{
        char a;

        puts("Vacation options: ");
        puts("A - Airfare");
        puts("B - Hotel");
        puts("C - Rental Car");
        scanf("%c", &a);

        switch(a)
        {
        case 'A':
        case 'a':
                puts("You have selected the airfare");
                break;
        case 'B':
        case 'b':
                puts("You have selected Hotel");
                break;
        case 'C':
        case 'c':
                puts("You have selected Rental Car");
                break;
        default:
                puts("That is an invalid choice");
        }

        return(0);
}
```

You can also address this problem by using C language functions that modify character case. That topic is covered in another chapter. Another way that program flow can be altered is when one or more statements are repeated over and over. This process is referred to as a loop.

## The While Loop

The C language offers several ways of looping. In this section we will discuss the while type of loop. You'll learn how to set up the loop, determine when to stop looping, and how to break out of a loop before it is done.

A loop is a repetitive way to control program execution. You must specify a condition that makes the loop repeat, a set of statements that repeat, and a way for the loop to stop. In the code below, a while loop counts from 1 to 10.

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int x;
6
7      x = 1;
8      while(x <= 10)
9      {
10         printf("%d\n",x);
11         x++;
12     }
13
14     return(0);
15 }
16
17
```

The looping condition is specified at line 8. It reads that while the value of variable x is less than or equal to 10—as long as that condition is true—the statements in the loop between the curly brackets at line 9 and 12 will repeat. The value of x is initialized at line 7.

At line 11, the value of variable x is incremented. So as long as x is inching up, the loop repeats until x is greater than 10. Build and run the code, and you'll see the values from 1 through 10 displayed.

Now, let's say you wanted to count to 20. Can you imagine where in the source code you will have to make that change? It is simple: Change the condition in the while loop to 20, instead of 10. Save that change, and then build and run the code.

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int x;
6
7      x = 1;
8      while(x <= 20)
9      {
10         printf("%d\n",x);
11         x++;
12     }
13
14     return(0);
15 }
16
17
```

Now, values 1 through 20 are displayed. Suppose instead of going by 1, you wanted to display only the even numbers from 2 to 20. This requires a little bit more thought because it changes two things: the initialization and how the value of variable x increases.

The first change is to initialize the variable x to 2 at line 7. If you're going to be counting by 2s, so start at 2. Then, modify line 11 so that the value of x is incremented by 2, which is not really an increment; it's a mathematical function. x equals the value of x plus 2.

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int x;
6
7      x = 2;
8      while(x <= 20)
9      {
10         printf("%d\n",x);
11         x = x + 2;
12     }
13
14     return(0);
15 }
16
17
```

Save, build and run the code. There you will see the even numbers between 2 and 20. It is also possible for loops to count backwards. If you were to count backwards, say from 10 to 1, can you think of how you would modify the code so that that would happen? Obviously, there are a few changes that would need to be made.

If you are going to start at 10, you need to change the initial value to 10. Then, the condition needs to change as well, because already, the loop wouldn't repeat. The condition should be: while x is greater than zero. Then the statement at line 11 needs to be changed as well. The value of x should be decremented each time the loop spins.

```c
1  #include <stdio.h>
2
3  int main()
4  {
5      int x;
6
7      x = 10;
8      while(x > 0)
9      {
10         printf("%d\n",x);
11         x--;
12     }
13
14     return(0);
15 }
16
17
```

Save, build and run the code. There, the loop counts from 10 to 1. Take a look at the code below:

```c
1  #include <stdio.h>
2  #include <stdlib.h>
3  #include <time.h>
4
5  int main()
6  {
7      int x, r;
8
9      srand((unsigned)time(NULL));                     /*Seed randomizer */
10
11     x = 10;
12     while(x > 0)
13     {
14         r = rand();
15         printf("%d\n", r);
16         x--;
17     }
18
19     return(0);
20
21 }
22
23
```

This code uses the `srand` and `rand` functions introduced in the previous chapter. These functions generate random numbers. In this case, a `while` loop displays ten random numbers. Build and run the code. Let us now discuss a couple of tricks to clean up the numbers.

The first is the modulus operator, which is a percent '%' sign. Modulus calculates the remainder of a value like leftovers. In fact, take a look at the code below to see a demonstration:

```c
#include <stdio.h>

int main()
{
        int a, b;

        a = 7;
        while(a < 30)
        {
                b = a % 7;                /* b equals a mod 7 */
                printf("%d %% 7 = %d\n",a,b);
                a++;
        }
        return(0);
}
```

Here, we're making use of a `C` program to teach you `C`. The `while` loop marches through the values `7` through `30`. It shows you how the modulus operator affects each of those values. Build and run the code.

The modulus operator gives you a remainder. So for example, `10 % 7` yields `3`. That's because `7` goes into `10` once, but with `3` remainders. You can see how the value is always going to be between `0` and `6` for mod `7`, no matter what the initial value is used.

Now in the code below, edit the value of line `15` so that the `printf` function displays the value of `r % 100`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main()
{
        int x, r;

        srand((unsigned)time(NULL));         /*Seed randomizer */
```
