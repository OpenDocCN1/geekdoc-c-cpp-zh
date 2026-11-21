+   21. Display the Airplane class in the Code and Text Editor window. Override the Drive method in the Airplane class, as follows:

```
public override void Drive()
{
    Console.WriteLine("Flying");
}
```

> Note IntelliSense displays a list of available virtual methods. If you select the Drive method from the IntelliSense list, Visual Studio automatically inserts into your code a statement that calls the base.Drive method. If this happens, delete the statement, as this exercise does not require it.

+   22. Display the Car class in the Code and Text Editor window. Override the Drive method in the Car class as follows:

```
public override void Drive()
{
    Console.WriteLine("Motoring");
}
```

+   23. On the Debug menu, click Start Without Debugging.

In the console window, notice that the Airplane object now displays the message Flying when the application calls the Drive method and the Car object displays the message Motoring.

+   24. Press Enter to close the application and return to Visual Studio 2010.

+   25. Display the Program.cs file in the Code and Text Editor window.

+   26. Add the statements shown here in bold to the end of the DoWork method:

```
static void DoWork()
{
    ...
    Console.WriteLine("\nTesting polymorphism");
    Vehicle v = myCar;
    v.Drive();
    v = myPlane;
    v.Drive();
}
```

This code tests the polymorphism provided by the virtual Drive method. The code creates a reference to the Car object using a Vehicle variable (which is safe, because all Car objects are Vehicle objects) and then calls the Drive method using this Vehicle variable. The final two statements refer to the Vehicle variable to the Airplane object and call what seems to be the same Drive method again.

+   27. On the Debug menu, click Start Without Debugging.