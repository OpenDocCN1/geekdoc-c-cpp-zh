```
{
    sendOff(this);
}
```

**scenario 3: invoking an overloaded constructor**
There are scenarios where there is a need to access a constructor of a class from within another constructor of the same class. In such cases this comes into play. We will see this concept in a later exercise in this chapter.

+   **21.** Explain the use of an overloaded constructor.
+   
+   This is like overloading any method; you would want an overloaded constructor in order to accommodate the different input values and input value types that you would choose to initialize your objects with at instantiation time. For example, if I have a class Person that has fields named lastName, firstName and age, I can for example have the following constructors:
+   
+   `public Person(string lastName, string firstname);`
+   `public Person(string lastName, int age);`
+   `public Person(string lastName, string firstname, int age);`
+   
+   The first constructor would be used when the code instantiating an object of class Person only has values for the fields lastName and firstName at hand at the time of object creation. In the second case, perhaps only the values for the fields lastName and age are at hand. In the third case values for all three fields are at hand at the time of object creation.
+   
+   Note that these reasons are not exhaustive.

+   **22.** Create a constructor to input and set all the fields of the previously defined class Vehicle.
+   
+   `public Vehicle(string license, string chassisNumber, VehicleTypes VehicleType, string color, ushort numOfWheels)`
+   `{`
+   `    this.license = license; //note the use of the keyword this (explained earlier)`
+   `    this.chassisNumber = chassisNumber;`
+   `    this.VehicleType = VehicleType;`
+   `    this.color = color;`
+   `    numberOfWheels = numOfWheels;`
+   `}`

+   **23.** Add a public method named SetLicense to the class Vehicle. This method should set the field license. The return type of the method should be void.
+   
+   `public class Vehicle`
+   `{`
+   `    // other fields and other code such as the constructor and other methods here...`
+   `    // void SetLicense(string license)`
+   `    {`
+   `        this.license = license;`
+   `    }`
+   `}`

+   **24.** Add a public method named SetChassisNumber to the class Vehicle. This method should set the field chassisNumber. The return type of the method should be void.
+   
+   `public void SetChassisNumber(string chassisNumber)`
+   `{`
+   `    this.chassisNumber = chassisNumber;`
+   `}`

+   **25.** In the parameterless constructor for the Vehicle class, add a line that prints “I am a Vehicle!”.
+   
+   `public Vehicle()`
+   `{`
+   `    Console.WriteLine("I am a Vehicle!");`
+   `}`

+   **26.** In Main, create an instance of the class Vehicle, naming it v01. Instantiate it using the parameterless constructor. What is the output to the console?
+   
+   (only method Main shown here)
+   
+   `static void Main(string[] args)`
+   `{`