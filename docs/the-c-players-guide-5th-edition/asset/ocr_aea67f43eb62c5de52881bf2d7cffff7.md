# **Trigonometric Functions**

The **Math** class also includes trigonometric functions like `sine`, `cosine`, and `tangent`. It is beyond this book’s scope to explain these trigonometric functions, but certain types of programs (including games) use them heavily. If you need them, the **Math** class is where to find them with the names `Sin`, `Cos`, and `Tan`. (There are others as well.) All expect angles in radians, not degrees.

```
```
 double y1 = Math.Sin(θ);
 double y2 = Math.Cos(θ);
```
```

# **Min, Max, and Clamp**

The **Math** class also has methods for returning the minimum and maximum of two numbers:

```
```
 int smaller = Math.Min(2, 10);
 int larger = Math.Max(2, 10);
```
```

Here, `smaller` will contain a value of **2** while `larger` will contain **10**.

There is another related method that is convenient: **Clamp**. This allows you to provide a value and a range. If the value is within the range, that value is returned. If that value is lower than the range, it produces the low end of the range. If that value is higher than the range, it produces the high end of the range:

```
```
 health += 10;
 health = Math.Clamp(health, 0, 100); // Keep it in the interval 0 to 100.
```
```

# **More**

This is a slice of some of the most widely used **Math** class methods, but there is more. Explore the choices when you have a chance so that you are familiar with the other options.

# **The MathF Class**

The **MathF** class provides many of the same methods as **Math** but uses `floats` instead of `doubles`. For example, **Math**’s **Pow** method expects `doubles` as inputs and returns a `double` as a result. You can cast that result to a `float`, but **MathF** makes casting unnecessary:

```
```
 float x = 3;
 float xSquared = MathF.Pow(x, 2);
```
```