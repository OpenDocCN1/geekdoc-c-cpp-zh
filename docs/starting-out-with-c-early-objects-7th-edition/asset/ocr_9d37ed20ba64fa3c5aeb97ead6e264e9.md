one class is a specialized case of the other. For example, consider a program that uses classes representing cars, trucks, and jet planes. Although those three types of classes in the real world are very different, they have many common characteristics: They are all modes of transportation, and they all carry some number of passengers. Because all of these classes could be based on a Vehicle class that has attributes and behaviors common to them all. This is illustrated in Figure 7-10.

# Figure 7-10

![](bbox=[0.05, 0.34, 0.4, 0.45])

In OOP terminology, the Vehicle class is the base class and the Car, Truck and Jet Plane classes are derived classes. All of the attributes and behaviors of the Vehicle class are inherited by the Car, Truck, and Jet Plane classes. The relationship implies that a car is a vehicle, a truck is a vehicle and a jet plane is a vehicle.

In addition to inheriting the attributes and behaviors of the base class, derived classes add their own. For example, the Car class might have attributes and behaviors that set and indicate the number of passengers it can carry, whether it is a truck or car, and the type of engine it has. The Truck class might have attributes and behaviors that set and indicate the maximum amount of weight it can carry, and how many miles it can travel before refueling. The Jet Plane class might have attributes and behaviors that set and indicate its altitude and flying speed. Derived classes are more specialized than the base class.