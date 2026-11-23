![](bbox=[0.27, 0.085, 0.73, 0.235])

When we run this program, we see from the console output that the age chosen is now correctly classified as either the age of an adult,

```
```
Age: 27
Adult
```
```

or the age of a minor,

```
```
Age: 2
Minor
```
```

Save the Ages program. We will return to it later in this chapter.

# Using the if-else Statement: A Graphical Example

Let's return to the RandomDiameter program. Currently, the if statement in this program sets the fill color to red only if the randomly selected diameter is greater than half of the width of the canvas:

```
```
size(200, 200);

int diameter;
diameter = int( random(5, width) );
println("Diameter: " + diameter);

if (diameter > (width / 2) )
{
fill(255, 0, 0);
}

ellipse(width / 2, height / 2, diameter, diameter);
```
```

Otherwise, if the chosen diameter is not greater than half of the width of the canvas (i.e., not greater than 100 pixels),

```
```
Diameter: 67
```
```

then the fill color of the circle drawn is white, Processing's default fill color: