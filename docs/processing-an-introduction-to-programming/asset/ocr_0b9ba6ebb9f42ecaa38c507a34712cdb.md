This error results because, in the first line of the program, we are now trying to store the value 50 in a variable named side before such a variable has been created by the declaration statement in the second line of the program.

Any variable must be declared before it can be used to store a value. Thus, we need to switch the order of these two statements back to what we had before:

```
int side;

side = 50;
rect(0, 0, 50, 50);
println(side);
```

Now, we are once again properly declaring the variable before we are assigning a value to it. Thus, when we run this program, we see the same square drawn on the canvas as before:

![](bbox=[0.435, 0.355, 0.555, 0.435])

Also, when the last statement of our program is performed,

```
println(side);
```

a copy of the int value currently stored in the side variable, 50, is retrieved and is used in our call to the println() function. We can visualize this as

```
int side;

side = 50;
rect(0, 0, 50, 50);
println(side);
```

![](bbox=[0.585, 0.575, 0.685, 0.635])

Thus, our call to the println() function essentially becomes

```
println(50);
```

As a result of this call to the println() function, we now see the value of our side variable displayed in the console:

50

To summarize, we declared a variable, then initialized this variable by assigning a starting value to it, and then used this variable in our program.

Save the Variable program. We will continue working with it in an upcoming section.