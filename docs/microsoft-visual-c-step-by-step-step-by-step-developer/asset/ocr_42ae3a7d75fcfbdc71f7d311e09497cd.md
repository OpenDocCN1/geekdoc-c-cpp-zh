Note You can write the keywords private and static in any order when you declare a field such as objectCount. However, the preferred order is private first, static second.

+   3. Add a statement to both Point constructors to increment the objectCount field, as shown in bold type in the code example that follows.

The Point class should now look like this:

```
class Point
{
    private int x, y;
    private static int objectCount = 0;

    public Point()
    {
        this.x = -1;
        this.y = -1;
        objectCount++;
    }

    public Point(int x, int y)
    {
        this.x = x;
        this.y = y;
        objectCount++;
    }
    ...
}
```

Each time an object is created, its constructor is called. As long as you increment the objectCount in each constructor (including the default constructor), objectCount will hold the number of objects created so far. This strategy works only because objectCount is a shared static field. If objectCount were an instance field, each object would have its own personal objectCount field that would be set to 1.

The question now is this: How can users of the Point class find out how many Point objects have been created? At the moment, the objectCount field is private and not available outside the class. A poor solution would be to make the objectCount field public. This strategy would break the encapsulation of the class, and you would then have no guarantee that the objectCount field’s value was correct because anyone could change the value in the field. A much better idea is to provide a public static method that returns the value of the objectCount field. This is what you’ll do now.

+   4. Add a public static method to the end of Point class called ObjectCount that returns an int but does not take any parameters. This method should return the value of the objectCount field, as shown in bold type here:

```
class Point
{
    ...
    public static int ObjectCount() => objectCount;
}
```