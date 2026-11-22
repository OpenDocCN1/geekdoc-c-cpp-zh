# Solution to the Assignments

# Class

1. Create a class Vehicle. The class should have two fields-no_of_seats and no_of_wheels. Create two objects-Motorcycle and Car for this class. Your output should show the descriptions for Car and Motorcycle.

Uml Class Diagram:

![](bbox=[0.08, 0.22, 0.46, 0.32])

Implementation:

[No need to include package statements. But once you understand the concept of package, we’ll see that it is very much handy to make an organized structure for our programs.]

```
package javaclassnotes.assignments;

class MyVehicle
{

int no_of_wheels;
int no_of_seats;
MyVehicle(int wheels,int seats)
{
    no_of_wheels=wheels;
    no_of_seats=seats;
}

public void showVehicle()
{
    System.out.print("Description.");
    System.out.println("\n*******************");
    System.out.println("It has "+ no_of_wheels+ " wheels");
    System.out.println("It has "+ no_of_seats+ " seats\n");
}
}
```