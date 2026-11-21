2. Open the Vehicles project, located in the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 12\\Vehicles folder in your Documents folder.

The Vehicles project contains the file Program.cs, which defines the Program class with the Main and DoWork methods that you have seen in previous exercises.

3. In Solution Explorer, right-click the Vehicles project, point to Add, and then click Class.

The Add New Item—Vehicles dialog box appears, enabling you to add a new file defining a class to the project.

4. In the Add New Item—Vehicles dialog box, verify that the Class template is highlighted in the middle pane, type Vehicle.cs in the Name box, and then click Add.

The file Vehicle.cs is created and added to the project and appears in the Code and Text Editor window. The file contains the definition of an empty class named Vehicle.

5. Add the StartEngine and StopEngine methods to the Vehicle class as shown next in bold:

```
class Vehicle
{
    public void StartEngine(string noiseToMakeWhenStarting)
    {
        Console.WriteLine("Starting engine: {0}", noiseToMakeWhenStarting);
    }

    public void StopEngine(string noiseToMakeWhenStopping)
    {
        Console.WriteLine("Stopping engine: {0}", noiseToMakeWhenStopping);
    }
}
```

All classes that derive from the Vehicle class will inherit these methods. The values for the noiseToMakeWhenStarting and noiseToMakeWhenStopping parameters will be different for each different type of vehicle and will help you to identify which vehicle is being started and stopped later.

6. On the Project menu, click Add Class.

The Add New Item—Vehicles dialog box appears again.

7. In the Name box, type Airplane.cs and then click Add.

A new file containing a class named Airplane is added to the project and appears in the Code and Text Editor window.

8. In the Code and Text Editor window, modify the definition of the Airplane class so that it inherits from the Vehicle class, as shown in bold here:

```
class Airplane : Vehicle
{
}
```