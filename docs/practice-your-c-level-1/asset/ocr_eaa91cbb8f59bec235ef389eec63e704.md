# # Chapter 26. Structures

This chapter presents exercises on C# structures, which are in certain aspects are similar to classes, however with notable differences.

| | | |
|---|---|---|
| 1. | What is a structure(struct)? | A structure is similar to a class in content, however:
1. It is a value type.
2. You cannot inherit from a structure, nor can a structure inherit from another type.
3. While a structure can have a constructor, it cannot have a destructor. |
| 2. | Explain when you might decide to use a struct instead of a class. | A struct is useful in the following scenarios:
1. When you simply need a data element that you want to use to keep related data items together in a single packet. For example the following struct might be useful for a conference attendee:
struct attendee
{
public string firstName;
public string lastName;
public string registrationNumber;
}
2. When there is no chance that inheritance is going to occur for the new type being considered, then a struct might be a sufficient structure to use. |
| 3. | Define a structure named Vehicle, with the following public members:
• make (string)
• regID (string)
• VehicleYear (ushort)
In the method Main, create an instance v01 of the structure and print out the values of its fields. | using System;
namespace practiceYourCSharp
{
struct Vehicle
{
public string make;
public string regID;// RegistrationID#
public ushort VehicleYear;
}
class Program
{
static void Main(string[] args)
{
Vehicle v01 = new Vehicle();
Console.Writeline("The Vehicle info is: make={0} regID={1}
year={2}", v01.make, v01.regID, v01.VehicleYear);
Console.ReadKey();
}
}
}
Notes: The output should indicate that make = null, regID = null and VehicleYear=0.The reason for this is that when you instantiate a structure, its value type values are initialized to their default values (unless otherwise set in a constructor). |
| 4. | Enhance the solution to the preceding exercise, declaring an instance v02 of the Vehicle structure, without using the new operator. Explain why this is possible. | Add the following to the method Main above:
Vehicle v02;
This is possible because a struct is a value type. |