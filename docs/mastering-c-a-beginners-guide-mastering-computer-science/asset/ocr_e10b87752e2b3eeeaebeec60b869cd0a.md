At the same time, the parameter type of the method (Shape) is less derived than the type that is being passed (Circle), so the call is type safe. Contravariance enable ShapeAreaComparer to sort a collection of any single type, as well as a mixed collection of types, that derive from Shape.⁸

```
using System;
using System.Collections.Generic;

abstract class Shape
{
    public virtual double Area { get {
    return 0; }} }

class Circle : Shape
{
    private double r;
    public Circle(double radius) { r =
radius; }
    public double Radius { get { return r;
    }
    public override double Area { get {
    return Math.PI * r * r; }} }

class ShapeAreaComparer : System.
Collections.Generic.IComparer<Shape>
{
    int IComparer<Shape>.Compare(Shape a,
    Shape b)
    {
    if (a == null) return b == null ?
    0 : -1;
```

⁸ https://csisolutions.wordpress.com/tag/generic-type/, Wordpress