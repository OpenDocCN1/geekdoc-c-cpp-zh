This statement causes the Ruby runtime to load the Trapezoid.rb script. The rubyScript object contains a reference to this script that you can use to invoke functions and access classes that are defined in this script.

+   15. After the comment TODO: Call the CreateTrapezoid method in the Ruby script to create a trapezoid object, add a statement that creates a dynamic object called rubyTrapezoid. Initialize the rubyTrapezoid variable with the value that the CreateTrapezoid method of the rubyScript object returns. Pass the vertexAlnDegrees, lengthSideAB, lengthSideCD, and heightOfTrapezoid variables as parameters to the CreateTrapezoid method.

This statement invokes the CreateTrapezoid function in the Ruby script. The DLR marshals the arguments that are specified and passes them as parameters to the CreateTrapezoid function. This function creates an instance of the Trapezoid class and returns it. The rubyTrapezoid object then holds a reference to this object.

> Note: The rubyScript variable is a dynamic object, so IntelliSense does not display the CreateTrapezoid method.

+   16. After the comment TODO: Return the trapezoid object, add a statement that returns the value in the rubyTrapezoid variable.

+   17. In the task list, locate the TODO: Use a StringBuilder object to construct a string holding the details of the trapezoid task, and then double-click this task. This task is located in the DisplayStatistics method.

+   18. After the comment, add a statement that creates a new StringBuilder object called builder.

+   19. After the comment TODO: Call the to_s method of the trapezoid object to return the details of the trapezoid as a string, add a statement that calls the ToString method of the trapezoid variable and appends the result to the end of the builder object.

The DLR automatically converts the ToString method call into a call to the to_s method in the Ruby object. The to_s method constructs a Ruby string, which is unmarshaled into a .NET Framework string.

+   20. After the comment TODO: Calculate the area of the trapezoid object by using the area method of the trapezoid class, add code that calls the area method of the trapezoid variable, converts the result into a string, and appends this string to the end of the builder object.