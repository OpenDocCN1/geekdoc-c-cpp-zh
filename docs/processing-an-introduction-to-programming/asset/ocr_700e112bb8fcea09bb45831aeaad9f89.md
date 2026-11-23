![](bbox=[0.43, 0.08, 0.59, 0.22])

Thus, our function call can be the following:

```
triangleArea(leg1, leg2);
```

We'll add a declaration of a variable, area, to hold the triangle area that will be returned by our new triangleArea() function:

```
float area;
```

We can now write:

```
float area;
area = triangleArea(leg1, leg2);
```

Finally, let's display the triangle area in the console:

```
float area;
area = triangleArea(leg1, leg2);
println("Area: " + area);
```

Our entire program is now

```
void setup()
{
size(300, 300);

int leg1;
leg1 = int( random(width) );
println("leg1: " + leg1);

int leg2;
leg2 = int( random(height) );
println("leg2: " + leg2);

triangle(0, 0, leg1, 0, 0, leg2);

float hypotenuse;
hypotenuse = hyp(leg1, leg2);
println("Hypotenuse: " + hypotenuse);
```