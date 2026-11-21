9. Add the TakeOff and Land methods to the Airplane class, as shown in bold here:

```
```
class Airplane : Vehicle
{
    public void TakeOff()
    {
        Console.WriteLine("Taking off");
    }

    public void Land()
    {
        Console.WriteLine("Landing");
    }
}
```
```

10. On the Project menu, click Add Class.
The Add New Item—Vehicles dialog box appears again.

11. In the Name box, type Car.cs and then click Add.
A new file containing a class named Car is added to the project and appears in the
Code and Text Editor window.

12. In the Code and Text Editor window, modify the definition of the Car class so that it
derives from the Vehicle class, as shown here in bold:

```
```
class Car : Vehicle
{
}
```
```

13. Add the Accelerate and Brake methods to the Car class, as shown in bold here:

```
```
class Car : Vehicle
{
    public void Accelerate()
    {
        Console.WriteLine("Accelerating");
    }

    public void Brake()
    {
        Console.WriteLine("Braking");
    }
}
```
```

14. Display the Vehicle.cs file in the Code and Text Editor window.

15. Add the virtual Drive method to the Vehicle class, as shown here in bold:

```
```
class Vehicle
{
    ...
    public virtual void Drive()
    {
        Console.WriteLine("Default implementation of the Drive method");
    }
}
```
```