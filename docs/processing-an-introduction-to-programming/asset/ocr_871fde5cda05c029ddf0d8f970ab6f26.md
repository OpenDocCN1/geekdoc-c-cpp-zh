Let's instead calculate the area of the square by making the following change:

```
size(200, 200);

int side;
side = 150;

rect(0, 0, side, side);
println("Side length of square: " + side);

int area;
area = pow(side, 2);
println("Area of square: " + area);
```

Unfortunately, as soon as we make this change, our call to the pow() function is now underlined,

```
area = pow(side, 2);
```

and we see the following error message in the Message Area:

# Type mismatch, "float" does not match with "int"

(As always, if you do not see the error message in the Message Area, then click on the underlined portion of the code, and it will appear.) Processing is alerting us to the fact that the pow() function returns a resulting value of type float. However, we have attempted to assign this returned float value to the area variable, which is currently declared to be of type int. Thus, we have a type mismatch in our assignment statement, one that we can visualize as:

![](bbox=[0.35, 0.6, 0.65, 0.66])

We can eliminate this type mismatch simply by declaring the area variable to be of type float:

```
size(200, 200);

int side;
side = 150;

rect(0, 0, side, side);
println("Side length of square: " + side);

float area;
area = pow(side, 2);
println("Area of square: " + area);
```