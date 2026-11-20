# Class

A class is an assembly of objects and represents a description of objects that share the same attributes and actions. It is used to narrate all of the characteristics and behavior of a type of Object.

Once instantiated, an object is generated that has all of the properties, methods, and other behavior defined within the Class.

A class should not be added with an object. The Class is the abstract concept for an object that is created at design time by the programmer. The objects based upon the Class are the concrete instances of the Class that occurs at run-time. For example, the Car class will define that all cars have a make, model, and color. The syntax and declaration example of Class:

```
namespace ClassTest
{
    public class Vehicle
    {
        //your code goes here..
    }
}
```

# Instantiating the Class

```
static void Main(string[] args)
{
    Vehicle car = new Vehicle();
    Console.WriteLine(car.ToString()); //
Outputs "ClassTest.Vehicle"
}
```