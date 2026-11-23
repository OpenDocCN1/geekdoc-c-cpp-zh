Or, we can draw the same triangle by using two variables to store the lengths of the two legs of the triangle and then use these two variables in the call to the triangle() function:

```
size(300, 300);

int leg1;
leg1 = 150;

int leg2;
leg2 = 200;
triangle(0, 0, leg1, 0, 0, leg2);
```

When we run this version of the program, we see the same triangle rendered on the canvas as before:

![](bbox=[0.35, 0.36, 0.65, 0.56])

The above program includes variables that store the lengths of the two legs of the right triangle. Let's calculate the length of the hypotenuse as well. According to the Pythagorean theorem, the following is true:

# hypotenuse² = leg1² + leg2²

Therefore, the following is also true:

# hypotenuse = √(leg1² + leg2²)

Thus, we can use Processing's sqrt() function to calculate the length of the hypotenuse. Whenever we use a function that returns a value, we will declare a variable to hold this returned value. We know that the return type of the sqrt() function is float, so we need to declare a float variable to hold the resulting value returned to us by this function:

```
float hypotenuse;
```