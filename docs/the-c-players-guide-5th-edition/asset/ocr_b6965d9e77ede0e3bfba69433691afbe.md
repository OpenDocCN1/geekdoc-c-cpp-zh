Let’s do a second example: scalar multiplication. Scalar multiplication is when we take a point and multiply it by a number. It has the effect of scaling the point by the amount indicated by the number. The point (1, 3) multiplied by 3 results in the point (1*3, 3*3) or (3, 9).

```
public static Point operator *(Point p, double scalar) =>
new Point(p.X * scalar, p.Y * scalar);
```

```
public static Point operator *(double scalar, Point p) => p * scalar;
```

I have defined two * operators rather than one. More on that in a second, but these two operators allow us to do this:

```
Point p = new Point(1, 3);
Point q = p * 3;
Point r = 3 * p;
```

When operators use different types, order often matters. If you want to support both orderings, you must define the operator twice, once for each order. One can call the other, so you don’t have to copy and paste the code. If we left off the second definition, the class would support p * 3 but not 3 * p.

If you are defining one of the unary operators, your operator would have just a single parameter, such as this negation operator:

```
public static Point operator -(Point p) => new Point(-p.X, -p.Y);
```

# When to Overload Operators

In any situation where you might overload an operator, you could also choose to use a method instead. How do you decide which to use? Use the version that makes your code the most understandable. The syntax around using operators is very concise (a - b is far shorter than a.Subtract(b)), but it only helps understandability if the meaning of subtraction for your type is intuitive.

# INDEXERS

You can define how the indexing operator ([ ]) works with your class by making one or more indexers. These have some commonality with operators but have more in common with properties. In some ways, they are like a property with a parameter, and some people refer to them as parameterful properties. (That’s a mouthful; I prefer indexer.)

Here’s an example indexer in a simple Pair class:

```
public class Pair
{
public int First { get; set; }
public int Second { get; set; }
public double this[int index]
{
get
{
if (index == 0) return First;
else return Second;
}
set
{
```