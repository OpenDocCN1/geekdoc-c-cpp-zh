# CHAPTER SEVEN

```
using System;
public class CreateEmployee
{
   public static void Main()
   {
      Employee myAssistant = new Employee();
      myAssistant.WelcomeMessage();
   }
}
```

Figure 7-4 The CreateEmployee program

![](bbox=[0.02, 0.34, 0.4, 0.46])

Figure 7-5 Output of the CreateEmployee program

In the output in Figure 7-5, the Employee's ID number is 0. By default, all unassigned numeric fields in an object are initialized to 0. When you compile the program in Figure 7-4, you receive a warning message:

Field 'Employee.idNumber' is never assigned to, and will always have its default value 0.

Of course, usually you want to provide a different value for each Employee's idNumber field. To accomplish this, you can create properties.

# TWO TRUTHS AND A LIE: CREATING OBJECTS

+   1. Declaring a class creates one object of a new data type.
+   2. After you declare a class, you must use the new operator to allocate memory for an object of that class and to instantiate it.
+   3. After an object has been instantiated, its public members can be accessed using the object's identifier, a dot, and a method call.

The false statement is #1. Declaring a class does not create any objects; it only describes what an object of that class will be.