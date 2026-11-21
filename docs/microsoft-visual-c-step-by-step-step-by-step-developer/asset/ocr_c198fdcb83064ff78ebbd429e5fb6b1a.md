To calculate the distance, you can use Pythagoras' theorem and compute the square root of the sum of the square of xDiff and the square of yDiff. The System.Math class provides the Sqrt method, which you can use to calculate square roots.

+   4. Declare a variable called distance of type double and use it to hold the result of the calculation just described.

```
public double DistanceTo(Point other)
{
    int xDiff = this.x - other.x;
    int yDiff = this.y - other.y;
    double distance = Math.Sqrt((xDiff * xDiff) + (yDiff * yDiff));
}
```

+   5. Add a return statement to the end of the DistanceTo method and return the value in the distance variable:

```
public double DistanceTo(Point other)
{
    int xDiff = this.x - other.x;
    int yDiff = this.y - other.y;
    double distance = Math.Sqrt((xDiff * xDiff) + (yDiff * yDiff));
    return distance;
}
```

You'll now test the DistanceTo method.

+   6. Return to the doWork method in the Program class. After the statements that declare and initialize the origin and bottomRight Point variables, declare a variable called distance of type double.

+   7. Initialize the double variable with the result obtained when you call the DistanceTo method on the origin object, passing the bottomRight object to it as an argument.

The doWork method should now look like this:

```
static void doWork()
{
    Point origin = new Point();
    Point bottomRight = new Point(2496, 1664);
    double distance = origin.DistanceTo(bottomRight);
}
```

> Note Microsoft IntelliSense should display the DistanceTo method when you type the period character after origin.