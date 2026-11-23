
produces the following output to the console:

```
May 28
```

Notice that after we used the print() function to generate output to the console on a single line, we called the println() function to display the last item of the current line of output and also to advance to the next line in the console:

```
print("May ");
println(28);
```

As a result of this call to the println() function, any subsequent output to the console will begin on the line after the one containing the date output.

Delete the two lines of code that currently comprise the Console program and save this program. We will continue working with this program in the next section.

## Displaying Multiple Items to the Console

A single call to the print() or println() function can also be used to output multiple items on a single line in the console. In Processing, there are two main techniques for accomplishing this.

The first technique is to separate the items by commas. These items will all be displayed on the same line of the console, but a space will be automatically inserted between each item. For example, the following statement,

```
println("May", 28);
```

produces the following console output:

```
May 28
```

Notice that a space is automatically inserted between the String value "May" and the int value 28. Similarly, the following statement,

```
println(5, 10);
```

produces the following output to the console:

```
5 10
```

Here, too, notice that a space is automatically inserted between the int value 5 and the int value 10.

The second technique for displaying multiple items on a single line in the console is to make use of String concatenation. This is the technique that will be used in this book.

For example, the following statement,

```
println("May" + 28);
```

produces this output to the console:

```
May28
```

Notice that a space is *not* automatically inserted between the items when String concatenation is used. Thus, any spaces we would like to separate the items must be explicitly included. For example, if we write

```
println("May " + 28);
```

then our two items are now separated by a space when they are output to the console:

```
May 28
```

Similarly, if we would like to use concatenation to output two *numeric* values separated by a space, then we can write a statement like the following:

```
println(5 + " " + 28);
```

This statement produces the following output to the console:

```
5 28
```

Save and close the `Console` program.

## Graphical Text in Processing

Select File > New to start a new program. Save this program as `CanvasText`.

![](img/d1536b76dc9068b304a24b0563beff53_159_0.png)

Processing also provides several functions for working with text on the canvas.

## The `text()` Function

The `text()` function will draw text on the canvas. The basic form of a call to the `text()` function is

```
text(value, column, row);
```

The parameters of the `text()` function are

- *value* The value to be displayed; this can be a value of primitive or `String` type
- *column* The pixel column number where the left edge of the text will be displayed on the canvas
- *row* The pixel row number where the baseline of the text will be displayed on the canvas

For example, the following program,

```
text("Hi!", width / 2, height / 2);
```

generates the following output to the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_160_0.png)

The current fill color determines the color of the text that is drawn on the canvas. Because Processing's default fill color is white, any text drawn on the canvas will be white unless we change the fill color using the `fill()` function prior to calling the `text()` function. For example, adding the following statement,

```
fill(0, 0, 0);
text("Hi!", width / 2, height / 2);
```

causes the text to be black when we run the program again:

![](img/d1536b76dc9068b304a24b0563beff53_160_1.png)

Save the CanvasText program. We will continue working with it in the next section.

### The textSize() Function

Return to the CanvasText program.

By default, the height of the text drawn by the `text()` function is 12 pixels. To change this height, we can use the `textSize()` function.

The basic form of a call to the `textSize()` function is

```
textSize(pixels);
```

The parameter is

- *pixels* The pixel height of the text to be displayed by a subsequent call to the `text()` function. (This will be the pixel height of the tallest characters.)

To illustrate, insert the following call to the textSize() function into our current CanvasText program:

```
fill(0, 0, 0);
textSize(32);
text("Hi!", width/2, height/2);
```

When we run this program, we now see the following text drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_161_0.png)

Save the CanvasText program. We will continue working with it in the next section.

## The textAlign() Function

Return to the CanvasText program.

By default, the text drawn by the text() function is left aligned relative to the pixel column specified. To change this alignment, we can use the textAlign() function.

The basic form of a call to the textAlign() function is

```
textAlign(align);
```

The parameter is

- align The LEFT, RIGHT, or CENTER constant

To illustrate, insert the following call to the textAlign() function into our current program:

```
fill(0, 0, 0);
textSize(32);
textAlign(CENTER);
text("Hi!", width/2, height/2);
```

When we run this program, we now see the following text drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_161_1.png)

Other functions related to drawing text on the canvas are explained in Processing's Reference.

Save and close the CanvasText program.

## Matching the Type of an Argument to the Type of a Parameter

Start a new program by selecting File > New. Then, save this new program with the name Functions.

![](img/d1536b76dc9068b304a24b0563beff53_162_0.png)

In most of the calls to Processing's drawing functions that we have made so far, we have used integers as the arguments. For example, in Chapter 2, we made calls to the size() function like the following:

```
size(150, 200);
```

Actually, the size() function is one of the few Processing drawing functions that requires us to supply an int value for each of its parameters. For example, if we write the following,

```
size(150.0, 200.0);
```

then Processing underlines the beginning of this statement:

```
size(150.0, 200.0);
```

Also, an error message appears in the Message Area:

> The function "size()" expects parameters like: "size(int, int)"

Processing is alerting us to the fact that the size() function has two parameters, both of which are int type. Thus, the two arguments that we supply to meet these parameter requirements of this function must both be int type as well. In other words, every time we call the size() function, we need to specify two int values. In this case, we received an error because we instead specified two float values as the two arguments. As we have learned, a float value cannot be used when an int value is expected.

How do we determine the types of the parameters required by a particular Processing function so that we can know what types of arguments we need to use when we call that function? Rest assured, from this point forward in this book, whenever a function is used for the first time, the types of any parameters it has will always be identified!

However, another option is to check the Reference that is built into Processing. To view the Reference, select Help > Reference. In Processing's Reference, we can look up the parameter list for any of Processing's functions. For example, if we look up the size() function in Processing's Reference, we see the syntax (basic form) of this function

```
Syntax size(w, h)
```

This entry in the Reference also tells us not only *how many* parameters are required but also the *type* of value that is expected for each of the parameters of the `size()` function. A brief explanation of each parameter is also provided:

- **Parameters:**
- w int: width of the display window in units of pixels
- h int: height of the display window in units of pixels

Here we see that the `size()` function does indeed have two parameters of type `int`. Thus, we must specify two arguments of type `int` whenever we call this function.

Similarly, if we look up the `point()` function in the Processing Reference, we see that the syntax (basic form) of this function is:

```
Syntax point(x, y)
```

Once again, the Reference entry also tells us what *type* of value is expected for each of the parameters of the `point()` function, along with a description of each parameter:

- **Parameters:**
- x float: x-coordinate of the point
- y float: y-coordinate of the point

Here, we see that the `point()` function has two parameters of type `float`. Thus, we must specify two arguments of type `float` whenever we call this function.

As it turns out, unlike the `size()` function, almost all of Processing's other drawing functions have parameters that are `float` type. In other words, these functions expect us to specify `float` arguments whenever we call them.

For example, because the `point()` function expects arguments of type `float`, we can write

```
point(50.2, 75.5);
```

and we will not receive an error message. However, as we have learned, Processing will use only *whole pixels* when it draws on the canvas, so it will essentially ignore any decimal places in these `float` arguments. Thus, the above call to the `point()` function will essentially become

```
point(50.0, 75.0);
```

In most of our calls to the drawing functions prior to this chapter, we used `int` arguments, even though all these functions (except for the `size()` function) were expecting `float` arguments. This didn't cause an error because, as we have learned,

an `int` value can be supplied wherever a `float` value is expected.
