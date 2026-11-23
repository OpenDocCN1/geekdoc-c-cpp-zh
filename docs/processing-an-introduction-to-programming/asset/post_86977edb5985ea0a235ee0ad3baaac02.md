
another line segment will be added at each pixel column, all the way to the right end of the canvas. Thus, when we run our program, we see the same console output as before:

```
0
1
2
3
:
252
253
254
255
```

However, the canvas output now looks like a single black rectangle:

![](img/d1536b76dc9068b304a24b0563beff53_352_0.png)

This black rectangle results because a black vertical line segment, one pixel wide, has been drawn from the top to the bottom of the canvas in every pixel column, from column 0 through column 255.

Recall that the stroke() function sets the stroke color that will be used to draw a point, line segment, or shape edge. Thus, as we count from 0 to 255, we can set all three of the RGB values of the stroke color to the current value of the count variable by inserting the following statement:

```
size(256, 50);
for (int count = 0; count <= 255; count = count + 1)
{
    println(count);
    stroke(count, count, count);
    line(count, 0, count, 49);
}
```

As a result, the stroke color will no longer be black each time a vertical line segment is drawn in a pixel column. Rather, the stroke color starts at black (0, 0, 0) when count is 0 and moves gradually toward white (255, 255, 255) as count progresses to 255. Because the current value of count is used for all three RGB numbers, each line segment that is added at each pixel column is the next shade lighter on the grayscale than the line segment in the preceding pixel column. Thus, when we run this program, we see the same console output as before,

```
0
1
2
3
```
252
253
254
255

but we now see a grayscale drawn on the canvas:

![](img/d1536b76dc9068b304a24b0563beff53_353_0.png)

This grayscale is comprised of 256 vertical line segments, each of which is the next lighter shade on the grayscale.

Save and close the Grayscale program.

## Counting through a Sequence with a for Statement:

### Revisiting an Example

Let's return to the Concentric program from Chapter 5. Select File > Save As and resave this program as ConcentricFor.

![](img/d1536b76dc9068b304a24b0563beff53_353_1.png)

In this program, we created a counting loop using a while statement. When we run this program, we see that this counting loop draws concentric circles on the canvas

![](img/d1536b76dc9068b304a24b0563beff53_353_2.png)

and displays each of the diameters of these circles in the console:

20
30
40
50
60
70
80
90
100
110
120
130
140

Our current program that produces this output consists of the following. Notice that this program includes all three of the characteristics of a counting loop:

```
size(150, 150);

int diameter;
diameter = 20; <——— 1) declares and initializes a counting variable

int step;
step = 10;

noFill();
strokeWeight(3);

while (diameter < width) <———— 2) has a loop condition that uses the counting variable
{
  println(diameter);
  ellipse(width / 2, height / 2, diameter, diameter);
  diameter = diameter + step;<——— 3) changes the value of the counting variable inside the loop in such a way that the loop condition will eventually become false, ending the loop
}
```

Because a for statement provides a more compact way of writing the counting loop we created with a while statement, we can easily make the following changes:

```
size(150, 150);

int step;
step = 10;

noFill();
strokeWeight(3);

for (int diameter = 20; diameter < width; diameter = diameter + step)
{
  println(diameter);
  ellipse(width / 2, height / 2, diameter, diameter);
}
```

When we run this modified version of the program, we see that the diameters displayed in the console are the same as before:

20
30
40
50
60
70
80
90
100
110
120
130
140

Also, the concentric circles drawn on the canvas are the same as before:

![](img/d1536b76dc9068b304a24b0563beff53_355_0.png)

If we would like to randomize the stroke color of each of these circles, we can insert the following statement:

```
stroke( random(256), random(256), random(256) );
```

Each of the nested calls to the `random()` function returns a random `float` value from 0.0 up to (but not including) 256.0. As in the case of most of Processing's drawing functions, the three RGB numbers we supply as arguments to the `stroke()` function are expected to be `float` values, but any decimal portions of these values are essentially ignored by this function. Thus, there is no need for us to convert these random `float` values to `int` values. Our program is now

```
size(150, 150);

int step;
step = 10;

noFill();
strokeWeight(3);

for (int diameter = 20; diameter < width; diameter = diameter + step)
{
    println(diameter);
    stroke( random(256), random(256), random(256) );
    ellipse(width / 2, height / 2, diameter, diameter);
}
```

When we run our program, we see the same console output as before, but our circles now have random stroke colors:

![](img/d1536b76dc9068b304a24b0563beff53_356_0.png)

Save and close the ConcentricFor program.

## Performing Actions a Specified Number of Times with a `for` Statement:

### Coin Flip Simulation Example

We have seen that one of the common uses of a counting loop is to count through a series of numbers such as 0–255. However, we have also seen that another common use of a counting loop is to perform a certain set of actions a specified number of times. For example, suppose we would like to simulate the flipping of a coin a certain number of times to see how many times “heads” is the result and how many times “tails” is the result Let’s write a program to do this.

![](img/d1536b76dc9068b304a24b0563beff53_356_1.png)

Select File > New to start a new program. Save this program as `CoinToss`.

![](img/d1536b76dc9068b304a24b0563beff53_356_2.png)

We will need a variable to keep track of the number of flips of a coin that we would like to simulate. For example, if we intend to simulate the flipping of the coin 10 times, we can write

```
int total;
total = 10;
```

We also need variables to keep track of the number of heads and the number of tails that result. Since we haven’t started counting yet, we’ll initialize these variables to zero:

```
int heads;
heads = 0;

int tails;
tails = 0;
```

We can simulate a flip of a coin by picking a 1 or a 2 at random, with a 1 counting as a “heads” result and a 2 counting as a “tails” result. Thus, we will also need a variable in which to store this random value representing the coin flip:

```
int total;
total = 10;

int heads;
heads = 0;

int tails;
tails = 0;

int flip;

for (int count = 1; count <= total; count = count + 1)
{
}
```

Next, let’s construct our `for` statement. In order to count from 1 up to the total number of times we wish to flip, we can write

```
int total;
total = 10;

int heads;
heads = 0;

int tails;
tails = 0;

int flip;

for (int count = 1; count <= total; count = count + 1)
{
}
```

In the body of a `for` statement, we specify the actions that we wish to repeat. First, to simulate the toss of the coin, we will pick a 1 or a 2 at random and store the result in the `flip` variable:

```
for (int count = 1; count <= total; count = count + 1)
{
    flip = int( random(1, 3) );
}
```

![](img/d1536b76dc9068b304a24b0563beff53_358_0.png)

Next, each time a value is chosen for flip, we need to check if it is 1 or 2. If the resulting value of flip is 1, we will consider this to be “heads.” In this case, we will display “heads” to the console and increment our heads variable by 1:

```
for (int count = 1; count <= total; count = count + 1)
{
    flip = int( random(1, 3) );
    if (flip == 1)
    {
        println("heads");
        heads = heads + 1;
    }
}
```

![](img/d1536b76dc9068b304a24b0563beff53_358_1.png)

Otherwise, the value assigned to flip is 2, which we consider to be “tails.” In this case, we will display “tails” to the console and increment our tails variable by 1:

```
for (int count = 1; count <= total; count = count + 1)
{
    flip = int( random(1, 3) );
    if (flip == 1)
    {
        println("heads");
        heads = heads + 1;
    }
    else // flip is 2
    {
        println("tails");
        tails = tails + 1;
    }
}
```

![](img/d1536b76dc9068b304a24b0563beff53_358_2.png)

Because we are nesting an if-else statement inside the for statement, it is important to keep our curly braces aligned and indented appropriately. We can also add a comment identifying the curly brace closing the for statement:

```
for (int count = 1; count <= total; count = count + 1)
{
    flip = int( random(1, 3) );
    if (flip == 1)
    {
        println("heads");
        heads = heads + 1;
    }
}
```
