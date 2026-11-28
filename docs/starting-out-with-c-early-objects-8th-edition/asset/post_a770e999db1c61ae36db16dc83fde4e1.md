

## 7.14 Introduction to Object-Oriented Analysis and Design

**CONCEPT:** Object-oriented analysis determines the requirements for a system to clarify what it must be able to do, what classes are needed, and how those classes are related. Object-oriented design then designs the classes and specifies how they will carry out their responsibilities.

So far you have learned the basics of writing a class, creating an object from the class, and using the object to perform operations. This knowledge is necessary to create an object-oriented application, but it is not the first step in designing the application. First a programmer or analyst must carefully analyze the problem to be solved to determine exactly what the program must be able to do. In OOP terminology, this phase of program development is known as the object-oriented analysis phase. During this time it is determined what classes are needed.

The process of object-oriented analysis typically includes the following steps:

- 1. Identify the classes and objects to be used in the program.
- 2. Define the attributes for each class.
- 3. Define the behaviors for each class.
- 4. Define the relationships between classes.

Let's look at each step more closely.

### 1. Identify the Classes and Objects.

Remember, a class is a package that consists of data and procedures that perform operations on the data. In order to determine the classes that will appear in a program, the programmer should think of the major data elements and decide what procedures or actions are required for each class. For example, consider a restaurant that uses an object-oriented program to enter customer orders. A customer order is a list of menu items with their respective prices. The restaurant uses this list to charge the customer, so a class could be created to model it. Also, the restaurant's menu has several main entrees, appetizers, side dishes, and beverages to choose from. A class could be designed to represent menu items as well.

Classes can be easily designed to model real-world objects, such as customer orders and a restaurant's menu items. Here are some other types of items that may be candidates for classes in a program:

- * User-interface components, such as windows, menus, and dialog boxes
- * Input/output devices, such as the keyboard, mouse, display, and printer
- * Physical objects, such as vehicles, machines, or manufactured products
- * Recordkeeping items, such as customer histories, and payroll records
- * A role played by a human (employee, client, teacher, student, and so forth).

### 2. Define Each Class's Attributes.

A class's attributes are the data elements used to describe an object instantiated from the class. They are the values needed for the object to function properly in the program.

Using the restaurant example, here is the beginning of a possible specification for a menuItem class.

```
Class name: MenuItem
Attributes: itemName
            price
            category // 1 = appetizer, 2 = salad, 3 = entrée
                     // 4 = side dish, 5 = dessert, 6 = beverage
```

And here is the beginning of a possible specification for a CustomerOrder class.

```
Class name: CustomerOrder
Attributes: orderNumber
            tableNumber
            serverNumber
            date
            items // a list of MenuItem objects
            totalPrice
            tip
```

### 3. Define Each Class’s Behaviors.

Once the class’s attributes have been defined, the programmer must identify the activities, or behaviors, each class must be capable of performing. For example, some of the activities the MenuItem class should be able to perform include

- changing a price
- displaying a price

Some of the activities the CustomerOrder class should be able to perform include

- accepting the information for a new order
- adding an item to an existing order
- returning any information on a previously stored order
- calculating the total price of all items on an order
- printing a list of ordered items for the kitchen
- printing a bill for the patron.

In C++, a class’s behaviors are its member functions.

### 4. Define the Relationships Between Classes.

The last step in our object-oriented analysis phase is to define the relationships that exist between and among the classes in a program. The possible relationships may be formally stated as

- Access
- Ownership (Composition)
- Inheritance.

Informally, these three relationships can be described as

- Uses-a
- Has-a
- Is-a.

The first relationship, access, allows an object to modify the attributes of another object. Normally, an object has attributes not accessible to parts of the program outside the object. These are known as private attributes. An access relationship between two objects means that one object will have access to the other object’s private attributes. When this relationship exists, it can be said that one object uses the other.

The second relationship, ownership, means that one object has another object as one of its members. For example, in our restaurant example, the CustomerOrder class has a list of MenuItem objects as one of its attributes. In OOP terminology, this type of relationship is also called composition.

The third relationship is inheritance. Sometimes a class is based on another class. This means that one class is a specialized case of the other. For example, consider a program that uses classes representing cars, trucks, and jet planes. Although those three types of classes in the real world are very different, they have many common characteristics: They are all modes of transportation, and they all carry some number of passengers. So each of the three classes could be based on a Vehicle class that has attributes and behaviors common to them all. This is illustrated in Figure 7-10.

### Figure 7-10

![](img/34e6087a6b084e502c9233c5b61bc3ee_502_0.png)

In OOP terminology, the Vehicle class is the base class and the Car, Truck and Jet Plane classes are derived classes. All of the attributes and behaviors of the Vehicle class are inherited by the Car, Truck, and Jet Plane classes. The relationship implies that a car is a vehicle, a truck is a vehicle and a jet plane is a vehicle.

In addition to inheriting the attributes and behaviors of the base class, derived classes add their own. For example, the Car class might have attributes and behaviors that set and indicate whether it is a sedan or a coupe and the type of engine it has. The Truck class might have attributes and behaviors that set and indicate the maximum amount of weight it can carry, and how many miles it can travel between refuelings. The Jet Plane class might have attributes and behaviors that set and indicate its altitude and heading. These added components of the derived classes make them more specialized than the base class.

These three types of relationships between classes, access, ownership, and inheritance, are discussed further in Chapter 11.

Once an enterprise and its operations have been analyzed, each class can be designed, and a set of programs can be developed to automate some of these operations.

### Finding the Classes

Let's look further at step 1 in the analysis process: identifying the classes. Over the years, software professionals have developed numerous techniques for doing this, but they all involve identifying the different types of real-world objects present in the problem, so that classes can be created for them. One simple and popular technique involves the following steps:

- 1. Get a written description of the problem domain.
- 2. Identify all the nouns (including pronouns and noun phrases) in the description. Each of these is a potential class.
- 3. Refine the list to include only the classes that are relevant to the problem.

Let's take a closer look at each of these steps.

### Write a Description of the Problem Domain

The *problem domain* is the set of real-world objects, parties, and major events related to the problem. If you understand the nature of the problem you are trying to solve, you can write a description of the problem domain yourself. If you do not thoroughly understand it, you should have an expert write the description for you.

For example, suppose we are programming an application that the manager of Joe's Automotive Shop will use to print service quotes for customers. Here is a description that an expert, perhaps Joe himself, might have written:

Joe's Automotive Shop services foreign cars and specializes in servicing cars made by Mercedes, Porsche, and BMW. When a customer brings a car to the shop, the manager gets the customer's name, address, and telephone number. The manager then determines the make, model, and year of the car, and gives the customer a service quote. The service quote shows the estimated parts charges, estimated labor charges, sales tax, and total estimated charges.

The problem domain description should include any of the following:

- Physical objects such as vehicles, machines, or products
- Any role played by a person, such as manager, employee, customer, teacher, or student
- The results of a business event, such as a customer order, or in this case a service quote
- Record-keeping items, such as customer histories and payroll records

### Identify All of the Nouns

The next step is to identify all of the nouns and noun phrases. (If the description contains pronouns, include them too.) Here's another look at the previous problem domain description. This time the nouns and noun phrases appear in bold.

**Joe's Automotive Shop** services **foreign cars**, and specializes in servicing **cars** made by **Mercedes**, **Porsche**, and **BMW**. When a **customer** brings a **car** to the **shop**, the **manager** gets the **customer's name**, **address**, and **telephone number**. The **manager** then determines the **make**, **model**, and **year** of the **car**, and gives the **customer** a **service quote**. The **service quote** shows the **estimated parts charges**, **estimated labor charges**, **sales tax**, and **total estimated charges**.

