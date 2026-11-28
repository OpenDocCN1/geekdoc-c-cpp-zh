You cannot change the number of elements in an array after the array has been declared. Some tricks exist to work around this limitation. But for now, just accept it as a rule. Also, don't forget that the first element in an array is *zero*, not *1*.

Humans start counting at *1*, the C language starts counting at *0*. An integer array CALORIES is declared at line 7 in the code below:

```
1        #include <stdio.h>
2
3        #define MEALS 3
4
5        int main()
6        {
7            int calories[MEALS];
8            int x, total;
9
10            total = 0;
11            puts("Calorie Counter");
12            for(x=0;x<MEALS;x++)
13            {
14                printf("Calories at meal %d: ",x+1);
15                scanf("%d",&calories[x]);
16                total = total + calories[x];
17            }
18            printf("You had a total of %d calories.\n",total);
19
20            return(0);
21        }
```

It has the MEALS element and the MEALS constant is set to 3 at line 3. A *for* loop at line 12 reads in three values. See how the *for* loop starts at *zero*. That comes in handy when working with arrays as the first element is *zero*.

In line 14, however, *1* is added to the looping variable *x*, which makes the numbers more accommodating to humans running the program. The *scanf* statement at line 15 reads the values into each array element. An array element is an individual variable, so the ampersand is required.

At line 16, the value input is added to the total variable. Now build and run the code. Type in some easy numbers to confirm the computer's math. You'll see the variable *total* is initialized at line 10. That is required. Otherwise, the variable may contain garbage. In C, variables are not initialized until they are assigned a value.