# To create a hierarchy of classes

+   1. Start Microsoft Visual Studio 2022, if it is not already running.

+   2. Open the Vehicles solution, which is located in the **\Microsoft Press\VCSBS\Chapter 12\ Vehicles** folder in your Documents folder.

The Vehicles project contains the file Program.cs, which defines the Program class with the Main and doWork methods that you have seen in previous exercises.

+   3. In Solution Explorer, right-click the Vehicles project, point to Add, and then select Class.

The Add New Item – Vehicles dialog opens.

+   4. In the Add New Item – Vehicles dialog, verify that the Class template is highlighted. In the Name box, type Vehicle.cs, and then select Add.

The file Vehicle.cs is created and added to the project and appears in the Code and Text Editor window. The file contains the definition of an empty class named Vehicle.

+   5. Add the StartEngine and StopEngine methods to the Vehicle class, as shown next in bold:

```
```csharp
class Vehicle
{
    public void StartEngine(string noiseToMakeWhenStarting)
    {
        Console.WriteLine($"Starting engine: {noiseToMakeWhenStarting}");
    }

    public void StopEngine(string noiseToMakeWhenStopping)
    {
        Console.WriteLine($"Stopping engine: {noiseToMakeWhenStopping}");
    }
}
```
```

All classes that derive from the Vehicle class will inherit these methods. The values for the noiseToMakeWhenStarting and noiseToMakeWhenStopping parameters will be different for each type of vehicle and will help you to identify which vehicle is being started and stopped later.

+   6. On the Project menu, select Add Class.

The Add New Item – Vehicles dialog opens again.

+   7. In the Name box, type Airplane.cs, and then select Add.

A new file containing a class named Airplane is added to the project and appears in the Code and Text Editor window.

+   8. In the Code and Text Editor window, modify the definition of the Airplane class so that it inherits from the Vehicle class, as shown in bold here:

```
```csharp
class Airplane : Vehicle
{
}
```
```