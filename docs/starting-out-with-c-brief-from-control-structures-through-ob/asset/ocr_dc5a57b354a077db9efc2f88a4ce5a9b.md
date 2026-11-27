| Name | ID Number | Department | Position |
|---|---|---|---|
| Susan Meyers | 47899 | Accounting | Vice President |
| Mark Jones | 39119 | IT | Programmer |
| Joy Rogers | 81774 | Manufacturing | Engineer |

The program should store this data in the three objects and then display the data for each employee on the screen.

# 3. car Class

Write a class named car that has the following member variables:

+   • **yearModel**. An int that holds the car's year model.
+   • **make**. A string that holds the make of the car.
+   • **speed**. An int that holds the car's current speed.

In addition, the class should have the following constructor and other member functions.

+   • **Constructor**. The constructor should accept the car's year model and make as arguments. These values should be assigned to the object's yearModel and make member variables. The constructor should also assign 0 to the speed member variable.
+   • **Accessor**. Appropriate accessor functions to get the values stored in an object's yearModel, make, and speed member variables.
+   • **accelerate**. The accelerate function should add 5 to the speed member variable each time it is called.
+   • **brake**. The brake function should subtract 5 from the speed member variable each time it is called.

Demonstrate the class in a program that creates a car object, and then calls the accelerate function five times. After each call to the accelerate function, get the current speed of the car and display it. Then, call the brake function five times. After each call to the brake function, get the current speed of the car and display it.

![](bbox=[0.04, 0.625, 0.18, 0.66])

# 4. Personal Information Class

Design a class that holds the following personal data: name, address, age, and phone number. Write appropriate accessor and mutator functions. Demonstrate the class by writing a program that creates three instances of it. One instance should hold your information, and the other two should hold your friends' or family members' information.

# 5. RetailItem Class

Write a class named RetailItem that holds data about an item in a retail store. The class should have the following member variables:

+   • **description**. A string that holds a brief description of the item.
+   • **unitsOnHand**. An int that holds the number of units currently in inventory.
+   • **price**. A double that holds the item's retail price.

Write a constructor that accepts arguments for each member variable, appropriate mutator functions that store values in these member variables, and accessor functions that return the values in these member variables. Once you have written the class,