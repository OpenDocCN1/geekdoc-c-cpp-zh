```
// TODO: Run the Ruby script that defines the Trapezoid class.
dynamic rubyScript = rubyRuntime.UseFile(rubyCode);
...
}
```

15. After the comment TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object, add a statement that creates a dynamic object called rubyTrapezoid. Initialize the rubyTrapezoid variable with the value that the CreateTrapezoid method of the RubyScript object returns. Pass the vertexXInDegrees, lengthSideAB, lengthSideCD, and heightOfTrapezoid variables as parameters to the CreateTrapezoid method.

This statement invokes the CreateTrapezoid function in the Ruby script. The DLR marshals the arguments that are specified and passes them as parameters to the CreateTrapezoid function. This function creates an instance of the Trapezoid class and returns it. The rubyTrapezoid object then holds a reference to this object.

**Note:** The rubyScript variable is a dynamic object, so IntelliSense does not display the CreateTrapezoid method.

Your code should resemble the following code example.

```
private dynamic CreateTrapezoid(int vertexXInDegrees, int
    lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
{
    // TODO: Call the CreateTrapezoid method in the Ruby script to
    create a trapezoid object.
    dynamic rubyTrapezoid = rubyScript.CreateTrapezoid(
        vertexXInDegrees, lengthSideAB, lengthSideCD,
        heightOfTrapezoid);
    ...
}
```

16. After the comment TODO: Return the trapezoid object, add a statement that returns the value in the rubyTrapezoid variable.

Your code should resemble the following code example.

```
private dynamic CreateTrapezoid(int vertexXInDegrees, int
    lengthSideAB, int lengthSideCD, int heightOfTrapezoid)
{
    ...
    // TODO: Return the trapezoid object.
}
```