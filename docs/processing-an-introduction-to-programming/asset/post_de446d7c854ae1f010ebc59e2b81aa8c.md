
else if (integer == 2)
{
    println("Blue Circle");
    fill(0, 0, 255);
    ellipse(width / 2, height / 2, width, height);
}
else // integer is 3
{
    println("Yellow Triangle");
    fill(255, 255, 0);
    triangle(width / 2, 0, 0, height, width, height);
}

Now, when we run this program, the output to the console and canvas is

integer is: 1
Red Square

![](img/d1536b76dc9068b304a24b0563beff53_242_0.png)

or

integer is: 2
Blue Circle

![](img/d1536b76dc9068b304a24b0563beff53_242_1.png)

or

integer is: 3
Yellow Triangle

![](img/d1536b76dc9068b304a24b0563beff53_242_2.png)

Save and close the Shapes program.

## Using the if-else-if-else Statement: Updating the Thermometer Example

Let's return to the Thermometer program from Chapter 3. Choose File > Save As and resave this program as TempColors.

![](img/d1536b76dc9068b304a24b0563beff53_243_0.png)

Recall, when we run this program,

```
int temperature;
temperature = int( random(100) );
println("Temperature: " + temperature + char(176) + "F" );

size(150, 50);

fill(255, 0, 0);
rect(0, 15, temperature, 20);
fill(0, 0, 0);
text(temperature, temperature, 15);
```

an int value from 0 to 100 is chosen as an outdoor temperature and is output to the console:

> Temperature: 60°F

On the canvas, a red rectangle is drawn that has a pixel length equal to this temperature (e.g., 60°, 60 pixels). This temperature is also displayed in black text at the end of the rectangle:

![](img/d1536b76dc9068b304a24b0563beff53_243_1.png)

Suppose that we would like to have more color possibilities for our thermometer program so that the color of the rectangle drawn provides a color-coded general description of the temperature: blue (cold), light blue (cool), yellow (mild), orange (warm), and red (hot).

| Temperature Range (°F) | Thermometer Color (Meaning) |
| :--- | :--- |
| below 40 | blue (cold) |
| 40 to 49 | light blue (cool) |
| 50 to 64 | yellow (mild) |
| 65 to 79 | orange (warm) |
| 80 and above | red (hot) |

An if-else-if-else statement will work very well for this. Notice that we have a continuous range of values:

![](img/d1536b76dc9068b304a24b0563beff53_244_0.png)

Whenever we would like to implement such a continuous range using an if-else-if-else statement, we need to identify the breakpoints in the range:

| Temperature Range (°F) | Thermometer Color (Meaning) |
| :--- | :--- |
| below 40 | blue (cold) |
| 40 to 49 | light blue (cool) |
| 50 to 64 | yellow (mild) |
| 65 to 79 | orange (warm) |
| 80 and above | red (hot) |

These breakpoints are the four temperatures that divide the range of temperatures into the five categories. For example, the breakpoint between the blue (cold) category and the light blue (cool) category occurs at 40°F. More specifically, the light blue (cool) category begins at 40°F, and any lower temperature falls into the blue (cold) category. Thus, we can test whether a temperature falls into the blue (cold) category and set the corresponding fill color by inserting the following:

```
if (temperature < 40)
{
    fill(0, 0, 255); // blue
    println("Cold");
}
```

The next breakpoint is 50°F, which divides the light blue (cool) category from the mild (yellow) category. Thus, we add the following else if clause:

```
if (temperature < 40)
{
    fill(0, 0, 255); // blue
    println("Cold");
}

else if (temperature < 50)
{
    fill(127, 226, 255); // light blue
    println("Cool");
}
```

At first glance, this logic might seem to be incorrect. After all, consider a temperature such as 32°F. This temperature is not only less than 40 but also less than 50. We might worry about the fact that 32°F not only satisfies the condition in our if clause,

```
if (temperature < 40)
{
    fill(0, 0, 255); // blue
    println("Cold");
}
```

but also satisfies the condition in the else if clause:

```
else if (temperature < 50)
{
    fill(127, 226, 255); // light blue
    println("Cool");
}
```

Thus, we might be concerned that the fill color for 32°F will be incorrectly set to light blue and incorrectly identified as “cool.” However, remember that if-else-if-else statements operate according to short-circuit evaluation. This means that as soon as a condition in one of the clauses of an if-else-if-else statement is determined to be true, then any following else if or else clauses are not performed. For example, if the temperature is 32°F, then the condition in the if clause is true. Thus, the fill color is set to blue, and this temperature is identified as “Cold” in the console. Afterward, because of short-circuit evaluation, Processing skips over any else if or else clauses that follow. In this particular case, our else if clause testing if the temperature is less than 50°F is not performed:

```
if (temperature < 40)
{
    fill(0, 0, 255); // blue
    println("Cold");
}
else if (temperature < 50)
{
    fill(127, 226, 255); // light blue
    println("Cool");
}
```

We can now complete our if-else-if-else statement by writing the following:

```
int temperature;
temperature = int( random(100) );
println("Temperature: " + temperature + char(176) + "F" );
size(150, 50);
if (temperature < 40)
{
    fill(0, 0, 255); // blue
    println("Cold");
}
```

```
else if (temperature < 50)
{
    fill(127, 226, 255); // light blue
    println("Cool");
}

else if (temperature < 65)
{
    fill(255, 255, 0); // yellow
    println("Mild");
}

else if (temperature < 80)
{
    fill(255, 127, 0); // orange
    println("Warm");
}

else // temperature is 80 or above
{
    fill(255, 0, 0); // red
    println("Hot");
}

rect(0, 15, temperature, 20);
fill(0, 0, 0);
text(temperature, temperature, 15);
```

Now, when we run the program, the correct temperature category is displayed in the console, and an appropriate colored rectangle is drawn on the canvas. These will be blue and “cold” (for temperatures less than 40°F),

**Temperature: 29°F**
**Cold**

![](img/d1536b76dc9068b304a24b0563beff53_246_0.png)

or light blue and “cool” (for temperatures of 40°F–49°F),

**Temperature: 47°F**
**Cool**

![](img/d1536b76dc9068b304a24b0563beff53_246_1.png)

or yellow and “mild” (for temperatures of 50°F–64°F),

**Temperature: 52°F**
**Mild**

![](img/d1536b76dc9068b304a24b0563beff53_247_0.png)

or orange and “warm” (for temperatures of 65°F–79°F),

Temperature: 71°F

Warm

![](img/d1536b76dc9068b304a24b0563beff53_247_1.png)

or red and “hot” (for temperatures of 80°F and above),

Temperature: 86°F

Hot

![](img/d1536b76dc9068b304a24b0563beff53_247_2.png)

Short-circuit evaluation also means whenever the condition of any given else if clause is performed, we can also assume that the conditions of any preceding clauses in the if statement have already proven to be false. For example, if the temperature is 71°F, then the conditions in the first three clauses of our if-else-if-else statement are performed, but they all turn out to be false. It is only after this that the condition for orange (warm) is performed and determined to be true. Thus, whenever the condition for orange (warm) is performed, we can assume that the conditions of three of the preceding clauses—for blue (cold), light blue (cool), and yellow (mild)—have already been performed and have all turned out to be false:

```
false
if (temperature < 40)
{
    fill(0, 0, 255); // blue
    println("Cold");
}

false
else if (temperature < 50)
{
    fill(127, 226, 255); // light blue
    println("Cool");
}

false
else if (temperature < 65)
{
    fill(255, 255, 0); // yellow
    println("Mild");
}
```

```
else if (temperature < 80)
{
    fill(255, 127, 0); // orange
    println("Warm");
}
else // temperature is 80 or above
{
    fill(255, 0, 0); // red
    println("Hot");
}
```

In other words, whenever we determine that the temperature is less than or equal to 80°F, we also already know that

- the temperature is *not* less than 40°F (the blue condition)
- the temperature is *not* less than 50°F (the light blue condition)
- the temperature is *not* less than 65°F (the yellow condition)

Thus, because of short-circuit evaluation, an if-else-if-else statement is able to implement continuous categorizing scales like the one in this example. We can visualize the logic of this if-else-if-else statement as the following flowchart:

![](img/d1536b76dc9068b304a24b0563beff53_248_0.png)

Save and close the TempColors program.
