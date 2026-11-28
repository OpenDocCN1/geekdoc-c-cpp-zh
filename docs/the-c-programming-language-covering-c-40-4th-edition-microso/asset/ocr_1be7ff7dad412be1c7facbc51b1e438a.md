The following is a declaration of a simple class named Point:

```
public class Point
{
    public int x, y;

    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
    }
}
```

Instances of classes are created using the new operator, which allocates memory for a new instance, invokes a constructor to initialize the instance, and returns a reference to the instance. The following statements create two Point objects and store references to those objects in two variables:

```
Point p1 = new Point(0, 0);
Point p2 = new Point(10, 20);
```

The memory occupied by an object is automatically reclaimed when the object is no longer in use. It is neither necessary nor possible to explicitly deallocate objects in C#.

# 1.6.1 Members

The members of a class are either static members or instance members. Static members belong to classes, and instance members belong to objects (instances of classes).

> ERIC LIPPERT 
>  The term “static” was chosen because of its familiarity to users of similar languages, rather than because it is a particularly sensible or descriptive term for “shared by all instances of a class.”

> JON SKEET 
>  I’d argue that “shared” (as used in Visual Basic) gives an incorrect impression, too. “Sharing” feels like something that requires one or more participants, whereas a static member doesn’t require any instances of the type. I have the perfect term for this situation, but it’s too late to change “static” to “associated-with-the-type-rather-than-with-any-specific-instance-of-the-type” (hyphens optional).

The following table provides an overview of the kinds of members a class can contain.