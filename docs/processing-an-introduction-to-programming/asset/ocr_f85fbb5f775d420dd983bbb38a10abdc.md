4) Write a function named `circleArea()` with a float parameter named `circleRadius`. Use this parameter along with Processing's `PI` constant to calculate and return the area of a circle that has a radius equal to `circleRadius`. The formula for the area of a circle with radius $r$ is

$A = \pi r^2$

![](bbox=[0.43, 0.22, 0.57, 0.3])

From the `setup()` function,

+   a) Declare a variable named `radius` and assign it a float value.
+   b) Call the `circleArea()` function using `radius` as an argument and assign the returned result to a variable named `area`.
+   c) Display both the value of `radius` and the value of `area` in the console.

```
Sample run

radius: 10.0
circle area: 314.15927
```

5) Modify the program in the preceding exercise to pick a diameter from 1 to 100 at random.

6) Write a function named `sphereVolume()` with a float parameter named `sphereRadius`. Use this parameter along with Processing's `PI` constant to calculate and return the volume of a sphere with a radius equal to `sphereRadius`. The formula for the volume of a sphere with radius $r$ is

$V = \frac{4}{3} \pi r^3$

![](bbox=[0.43, 0.75, 0.57, 0.84])

(Hint: Watch out for integer division.)