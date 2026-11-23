**Before:**
int 75
side

**After:**
int 50
side

Thus, at this point in the program, the value stored in our side variable is changed from 75 to 50. This means that we can now reuse side to draw the second square and output the new value of side simply by copying the calls to the rect() function and println() function that we used for the first square:

```
int side;

side = 75;
rect(0, 0, side, side);
println(side);

side = 50;
rect(0, 0, side, side);
println(side);
```

Indeed, when we run our program, we now see a second square drawn on top of the first square,

![](bbox=[0.435, 0.475, 0.565, 0.565])

and our console output of the two values of the two side lengths is now

```
75
50
```

How did our changes achieve these results? To clarify this, let's step through our program, one statement at a time. This is known as tracing the flow of execution.

It is important to remember that the statements of a program are performed in sequence, the order in which they are listed in our program.

```
int side;

side = 75;
rect(0, 0, side, side);
println(side);

side = 50;
rect(0, 0, side, side);
println(side);
```