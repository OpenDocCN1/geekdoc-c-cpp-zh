In the following exercise, you will declare a class that models a point in two-dimensional space. The class will contain two private fields for holding the x and y coordinates of a point and will provide constructors for initializing these fields. You will create instances of the class by using the new keyword and calling the constructors.

# Write constructors and create objects

+   1. Start Visual Studio 2010 if it is not already running.

+   2. Open the Classes project located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 7\Classes folder in your Documents folder.

+   3. In Solution Explorer, double-click the file Program.cs to display it in the Code and Text Editor window.

+   4. Locate the Main method in the Program class.

The Main method calls the DoWork method, wrapped in a try block and followed by a catch handler. With this try/catch block, you can write the code that would typically go inside Main in the DoWork method instead, safe in the knowledge that it will catch and handle any exceptions.

+   5. Display the file Point.cs in the Code and Text Editor window.

This file defines a class called Point, which you will use to represent the location of a point defined by a pair of x and y coordinates. The Point class is currently empty.

+   6. Return to the Program.cs file, and locate the DoWork method of the Program class. Edit the body of the DoWork method, and replace the // to do comment with the following statement:

```
Point origin = new Point();
```

+   7. On the Build menu, click Build Solution.

The code builds without error because the compiler automatically generates the code for a default constructor for the Point class. However, you cannot see the C# code for this constructor because the compiler does not generate any source language statements.

+   8. Return to the Point class in the file Point.cs. Replace the // to do comment with a public constructor that accepts two int arguments called x and y and that calls the Console.WriteLine method to display the values of these arguments to the console, as shown in bold type in the following code example. The Point class should look like this:

```
class Point
{
    public Point(int x, int y)
    {
        Console.WriteLine("x:{0}, y:{1}", x, y);
    }
}
```