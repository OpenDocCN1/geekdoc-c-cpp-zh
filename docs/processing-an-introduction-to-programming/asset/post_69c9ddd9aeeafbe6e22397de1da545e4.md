
Our current program is

```
int side;

side = 75;
rect(0, 0, side, side);
println(side);
```

When we run this program, we see on the canvas a square with a side length of 75 pixels.

![](img/d1536b76dc9068b304a24b0563beff53_131_1.png)

The console output

75

also demonstrates that the value currently stored in our side variable is 75. We can visualize this variable as

![](img/d1536b76dc9068b304a24b0563beff53_131_2.png)

Once we have declared, initialized, and used a variable, we are also able to reassign a new value to our variable as many times as we would like to do so within a single program. To illustrate, let's make some additions to our program so that, after drawing the current square that has a side length of 75 pixels, it then draws a second square that has a smaller side length, 50 pixels:

![](img/d1536b76dc9068b304a24b0563beff53_131_3.png)

As we'll see, we are able to draw this second square with a side length of 50 pixels simply by reassigning a new int value, 50, to our side variable and then reusing the side variable in our calls to the rect() and println() functions.

In order to assign a new value to side, do we need to declare this variable again? Let's try inserting a second declaration statement for our side variable:

```
int side;

side = 75;
rect(0, 0, side, side);
println(side);
```

Immediately, an underline appears under this second declaration of a side variable:

```
int side;
```

Also, the following error message appears in the Message Area:

```
# Duplicate local variable side
```

We are attempting here to declare a second variable with the name side, and this is not permitted. We cannot have two variables with the same name in this program.*

![](img/d1536b76dc9068b304a24b0563beff53_132_0.png)

The fact is, we do not need to declare side a second time. As the term variable suggests, the values of variables are allowed to vary. Thus, what we want to do here is simply reassign a new value to our side variable so that we can then reuse our side variable to draw the second square. We'll reassign a new value to side simply by adding the following assignment statement at the end of our current program:

```
int side;

side = 75;
rect(0, 0, side, side);
println(side);

side = 50;
```

This assignment has the effect of replacing the int value that was stored in our side variable, 75, with the int value 50. We can visualize this change as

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

![](img/d1536b76dc9068b304a24b0563beff53_133_0.png)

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

When we run our program, the first statement listed is the first statement performed:

```
int side;
```

This declaration statement has the behind-the-scenes effect of setting aside a storage location in the computer’s memory that can hold an int value and can be referred to with the name “side.” We can visualize this variable as

![](img/d1536b76dc9068b304a24b0563beff53_134_0.png)

Next, the second statement is performed:

```
int side;
side = 75;
```

This second statement is an assignment statement. It has the effect of initializing our variable by storing the int value 75 in our side variable. We can visualize the result of this assignment statement as

![](img/d1536b76dc9068b304a24b0563beff53_134_1.png)

When the third statement is performed,

```
int side;
side = 75;
rect(0, 0, side, side);
```

the rect() function is called using the width and height of the rectangle, respectively. A copy of the value currently stored in the side variable, 75, is retrieved for each of these two references to the side variable in the call to the rect() function. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_134_2.png)

Thus, this call to the rect() function essentially becomes

```
rect(0, 0, 75, 75);
```

When this third statement is performed using these retrieved values of the side variable, the first square is drawn:

![](img/d1536b76dc9068b304a24b0563beff53_135_0.png)

The fourth statement,

```
int side;
side = 75;
rect(0, 0, side, side);
println(side);
```

also contains a reference to the `side` variable. Thus, a copy of the value currently stored in the `side` variable, 75, is retrieved. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_135_1.png)

Thus, this call to the `println()` function essentially becomes

```
println(75);
```

As a result, this value is displayed in the console:

```
75
```

The fifth statement reassigns a new int value, 50, to our `side` variable:

```
int side;
side = 75;
rect(0, 0, side, side);
println(side);
side = 50;
```

We can visualize the result of this assignment statement as

![](img/d1536b76dc9068b304a24b0563beff53_135_2.png)

When the sixth statement is performed,

```
int side;
side = 75;
rect(0, 0, side, side);
println(side);
side = 50;
rect(0, 0, side, side);
```

the rect() function is once again called using the side variable as the arguments specifying the rectangle's width and height, respectively. A copy of the value currently stored in the side variable, 50, is retrieved for each of these two references to the side variable in the call to the rect() function. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_136_0.png)

Thus, this call to the rect() function essentially becomes

```
rect(0, 0, 50, 50);
```

When this sixth statement is performed using these retrieved values of the side variable, the second square is drawn. This second smaller square is drawn on top of the first, larger, 75-pixel-sided square because, according to Processing's stacking order, the last element drawn on the canvas is always drawn on top of any elements that are already on the canvas.

![](img/d1536b76dc9068b304a24b0563beff53_136_1.png)

The seventh and final statement,

```
int side;
side = 75;
rect(0, 0, side, side);
println(side);
side = 50;
rect(0, 0, side, side);
println(side);
```

also contains a reference to the side variable. Thus, a copy of the value currently stored in the side variable, 50, is retrieved. We can visualize this as

![](img/d1536b76dc9068b304a24b0563beff53_137_0.png)

```
println(side);
```

This call to the println() function essentially becomes

```
println(50);
```

As a result, this second value is also displayed in the console:

```
50
```

Thus, the total console output of this program is

```
75
50
```

This completes our trace of the sequential performance of all the statements in our program. A single variable can be reassigned and reused as many times as we would like. For example, if we would like to add a third, even smaller square with a side length of 25 pixels, we simply reassign 25 to our side variable and once again copy the calls to rect() and println() functions that we used for the other two squares:

```
int side;

side = 75;
rect(0, 0, side, side);
println(side);

side = 50;
rect(0, 0, side, side);
println(side);

side = 25;
rect(0, 0, side, side);
println(side);
```

When we run this program, we now see three squares drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_137_1.png)
