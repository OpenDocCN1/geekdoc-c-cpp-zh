# Listing 12: Vehicle Class and its Car Subclass

```
class vehicle
{
    public void start()
    {
        System.out.println("Starting a vehicle");
    }
}
class Car extends vehicle
{
    public void drive()
    {
        System.out.println("Driving a Car");
    }
}
```

In Listing 12, you have created the Vehicle class, which contains the start() method, and a subclass, Car, which contains the drive() method. Let's create a new class, Aircraft, which contains the fly() method. The Aircraft class extends the Vehicle class, as shown in Listing 13 (you can find the Aircraft.java file on the CD in the code\chapter1 folder):

# Listing 13: Showing the Aircraft Class

```
class Aircraft extends vehicle
{
    public void fly()
    {
        System.out.println("Flying a plane");
    }
}
```

Listing 13 shows the Aircraft class that is derived from the Vehicle class. Figure 17 shows the hierarchy of this inheritance relationship:

![](bbox=[0.4, 0.6, 0.65, 0.65])

# Figure 17: Representing the Inheritance Hierarchy

Figure 17 displays the inheritance hierarchy of the hierarchical inheritance relationship. To understand the implementation of the hierarchical inheritance relationship, let's create the Heir_inh class, which implements this type of relationship, as shown in Listing 14 (you can find the Heir_inh.java file on the CD in the code\chapter1 folder):

# Listing 14: Showing the Heir_inh Class

```
public class Heir_inh {
    public static void main(String[] args)
    {
        car c = new car();
        c.start();
        c.drive();
    }
}
```