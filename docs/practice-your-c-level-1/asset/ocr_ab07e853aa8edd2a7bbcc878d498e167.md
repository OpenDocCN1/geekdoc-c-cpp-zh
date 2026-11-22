41. For the earlier declared object car01, write code in Main to print its fields VehicleType, numberOfWheels and color using the methods defined in the preceding exercise.
Explain the output of the program.
Add the following lines of code to Main:

```
Console.WriteLine("Vehicle type={0}",car01.GetVehicleType());
Console.WriteLine("number Of Wheels={0}",car01.GetNumberOfWheels()));
Console.WriteLine("color={0}",car01.GetColor()));

```

# Output

I am a Vehicle!
Vehicle type=0
numberOfWheels=0
color=

# Explanation

The reason for the output is as follows:
Line 1: This is because the parameterless constructor of the parent class is called (This was explained in the solution to exercise 34).
Line 2: When there is no explicit initialization of fields, the fields are initialized by C# to their default values. VehicleType being an enum, it is initialized to the element of the enum with the value 0; and if there is no element defined to be of value 0 the enum variable is initialized to the value 0 (See the chapter on Enumerations).
Line 3: If not explicitly initialized, numerical values are initialized to their default: 0.
Line 4: Similarly, if not explicitly initialized, a string field is initialized to null and thus no value is printed.
Note(s): Observe that due to inheritance the object of class Car has inherited the methods of its parent class and is employing them as its own.

42. Create a parameterless constructor for the class Car. Have it set the enum field VehicleType to the value car and the field numberOfWheels to 4. Then create an instance car01 of the class Car and print out the same fields as in exercise 41.
Explain the output of the program.

```
public class Car : Vehicle
{
    //... other parts of the class here ...

    public Car() // Constructor
    {
        VehicleType = VehicleTypes.car;
        numberOfWheels = 4;
    }
}

```

Main is as in the preceding exercise.

# Output

I am a Vehicle!
Vehicle type=car
numberOfWheels=4
color=

# Explanation

The reason for the output is as follows: the parameterless constructor of the class Car which we just defined in this exercise (in the preceding exercise since we didn't explicitly create a constructor for Car, the compiler did so for us) was invoked.
A line by line analysis of the output follows below:
Line 1: Now indeed the parameterless constructor of the class is being called. However it invoked the parameterless constructor of its parent class before itself ran. The parents' constructor prints out the string "I am a Vehicle!".
Line 2: We initialized the VehicleType to VehicleTypes.car in the constructor for the class Car.