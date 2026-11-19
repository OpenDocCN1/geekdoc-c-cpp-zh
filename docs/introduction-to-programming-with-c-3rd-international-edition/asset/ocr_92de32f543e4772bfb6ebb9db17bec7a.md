+   10.13 How do you declare an array of 10 string objects?

+   10.14 What is the output in the following code?

```
int main()
{
   string cities[] = {"Atlanta", "Dallas", "Savannah"};
   cout << cities[0] << endl;
   cout << cities[1] << endl;
   return 0;
}
```

static versus instance

# 10.5 Instance and Static Members

> A static variable is shared by all objects of the class. A static function cannot access instance members of the class.

instance data field instance variables

The data fields used in the classes so far are known as instance data fields, or instance variables. An instance variable is tied to a specific instance of the class; it is not shared among objects of the same class. For example, suppose that you create the following objects using the Circle class in Listing 9.9, CircleWithPrivateDataFields.h:

```
Circle circle1;
Circle circle2(5);
```

The radius in circle1 is independent of the radius in circle2 and is stored in a different memory location. Changes made to circle1's radius do not affect circle2's radius, and vice versa.

static variable

If you want all the instances of a class to share data, use static variables, also known as class variables. Static variables store values for the variables in a common memory location. Accordingly, all objects of the same class are affected if one object changes the value of a static variable. C++ supports static functions as well as static objects. Static functions can be called without creating an instance of the class. Recall that instance functions can only be called from a specific instance.

static function instance function

Let us modify the Circle class by adding a static variable numberOfObjects to count the number of Circle objects created. When the first object of this class is created, numberOfObjects is 1. When the second object is created, numberOfObjects becomes 2. The UML of the new circle class is shown in Figure 10.10. The Circle class defines the instance variable radius and the static variable numberOfObjects, the instance functions getRadius, setRadius, and getArea, and the static function getNumberOfObjects. (Note that static variables and functions are underlined in the UML diagram.)

UML Notation:
+ public variables or functions
- private variables or functions
underline: static variables or functions

![](bbox=[0.1, 0.755, 0.9, 0.91])

FIGURE 10.10 The instance variables, which belong to the instances, have memory storage independent of one another. The static variables are shared by all the instances of the same class.