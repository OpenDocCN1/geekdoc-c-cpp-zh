# The System.IComparable and System.IComparable<T> interfaces

The algorithm for inserting a node into a binary tree requires you to compare the value of the node that you're inserting with nodes already in the tree. If you're using a numeric type, such as int, you can use the <, >, and == operators. However, if you're using some other type, such as Mammal or Circle described in earlier chapters, how do you compare objects?

If you need to create a class that requires you to be able to compare values according to some natural (or possibly unnatural) ordering, you should implement the IComparable interface. This interface contains a method called CompareTo, which takes a single parameter specifying the object to be compared with the current instance and returns an integer that indicates the result of the comparison, as summarized by the following table:

| Value | Meaning |
| --- | --- |
| Less than 0 | The current instance is less than the value of the parameter. |
| 0 | The current instance is equal to the value of the parameter. |
| Greater than 0 | The current instance is greater than the value of the parameter. |

As an example, consider the Circle class described in Chapter 7. Let's look at it again here:

```
class Circle
{
    public Circle(int initialRadius)
    {
        radius = initialRadius;
    }

    public double Area()
    {
        return Math.PI * radius * radius;
    }

    private double radius;
}
```

You can make the Circle class “comparable” by implementing the System.IComparable interface and providing the CompareTo method. In this example, the CompareTo method compares Circle objects based on their areas. A Circle with a larger area is considered to be greater than a circle with a smaller area.

```
class Circle : System.IComparable
{
    ...

    public int CompareTo(object obj)
    {
        Circle cirObj = (Circle)obj; // cast the parameter to its real type
        if (this.Area() == cirObj.Area())
            return 0;
        return 0;
    }
}
```