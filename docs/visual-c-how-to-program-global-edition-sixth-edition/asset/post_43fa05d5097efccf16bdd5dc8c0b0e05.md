
## Object-Oriented Programming: Inheritance

![](img/0bb58a0bf8cd9ce396869b1f2d921360_475_0.png)

## Objectives

- Understand how inheritance promotes software reusability.
- Create a derived class that inherits attributes and behaviors from a base class.
- Override base-class methods in derived classes.
- Use access modifier `protected` to give derived-class methods access to base-class members.
- Access base-class members with `base`.
- Understand how constructors are used in inheritance hierarchies.
- See an overview of the methods of class `object`, the direct or indirect base class of all classes.

- 11.1 Introduction
- 11.2 Base Classes and Derived Classes
- 11.3 protected Members
- 11.4 Relationship between Base Classes and Derived Classes
- 11.4.1 Creating and Using a CommissionEmployee Class
- 11.4.2 Creating a BasePlusCommissionEmployee Class without Using Inheritance
- 11.4.3 Creating a CommissionEmployee–BasePlusCommissionEmployee Inheritance Hierarchy
- 11.4.4 CommissionEmployee–BasePlusCommissionEmployee Inheritance Hierarchy Using protected Instance Variables
- 11.4.5 CommissionEmployee–BasePlusCommissionEmployee Inheritance Hierarchy Using private Instance Variables
- 11.5 Constructors in Derived Classes
- 11.6 Software Engineering with Inheritance
- 11.7 Class object
- 11.8 Wrap-Up
- Summary | Terminology | Self-Review Exercises | Answers to Self-Review Exercises | Exercises

### 11.1 Introduction

This chapter continues our discussion of object-oriented programming (OOP) by introducing one of its primary features—inheritance, a form of software reuse in which a new class is created by absorbing an existing class’s members and enhancing them with new or modified capabilities. Inheritance lets you save time during app development by reusing proven, high-performance and debugged high-quality software. This also increases the likelihood that a system will be implemented effectively.

The existing class from which a new class inherits members is called the base class, and the new class is the derived class. Each derived class can become the base class for future derived classes. A derived class normally adds its own fields, properties and methods. Therefore, it’s more specific than its base class and represents a more specialized group of objects. Typically, the derived class exhibits the behaviors of its base class and additional ones that are specific to itself.

The direct base class is the base class from which a derived class explicitly inherits. An indirect base class is any class above the direct base class in the class hierarchy, which defines the inheritance relationships among classes. The class hierarchy begins with class object—a C# keyword that’s an alias for System.Object in the Framework Class Library. Every class directly or indirectly extends (or “inherits from”) object. Section 11.7 lists class object’s methods, which every other class inherits. In single inheritance, a class is derived from one direct base class. C# supports only single inheritance. In Chapter 12, OOP: Polymorphism and Interfaces, we explain how you can use interfaces to realize many of the benefits of multiple inheritance (i.e., inheriting from multiple direct base classes) while avoiding the associated problems that occur in some programming languages.

Experience in building software systems indicates that significant amounts of code deal with closely related special cases. When you’re preoccupied with special cases, the details can obscure the big picture. With object-oriented programming, you can, when appropriate, focus on the commonalities among objects in the system rather than the special cases.

We distinguish between the is-a relationship and the has-a relationship. Is-a represents inheritance. In an is-a relationship, an object of a derived class also can be treated as an object of its base class. For example, a car is a vehicle, and a truck is a vehicle. By contrast, *has-a* represents composition (see Chapter 10). In a *has-a* relationship, an object contains as members references to other objects. For example, a car *has a* steering wheel, and a car object *has a* reference to a steering-wheel object.

New classes can inherit from classes in **class libraries**. Organizations develop their own class libraries and can take advantage of others available worldwide. Some day, most new software likely will be constructed from **standardized reusable components**, just as automobiles and most computer hardware are constructed today. This will facilitate the development of more powerful, abundant and economical software.

### 11.2 Base Classes and Derived Classes

Often, an object of one class is *an object of* another class as well. For example, in geometry, a rectangle *is a* quadrilateral (as are squares, parallelograms and trapezoids). Thus, class `Rectangle` can be said to inherit from class `Quadrilateral`. In this context, class `Quadrilateral` is a **base class** and class `Rectangle` is a **derived class**. A rectangle is a specific type of quadrilateral, but it’s incorrect to claim that every quadrilateral *is a* rectangle—the quadrilateral could be a parallelogram or some other shape. Figure 11.1 lists several simple examples of base classes and derived classes—base classes tend to be more *general*, and derived classes tend to be more *specific*.

| Base class | Derived classes |
| :--- | :--- |
| Student | GraduateStudent, UndergraduateStudent |
| Shape | Circle, Triangle, Rectangle |
| Loan | CarLoan, HomeImprovementLoan, MortgageLoan |
| Employee | Faculty, Staff, HourlyWorker, CommissionWorker |
| SpaceObject | Star, Moon, Planet, FlyingSaucer |
| BankAccount | CheckingAccount, SavingsAccount |

**Fig. 11.1** | Inheritance examples.

Because every derived-class object is *an object of* its base class, and one base class can have *many* derived classes, the set of objects represented by a base class is typically larger than the set of objects represented by any of its derived classes. For example, the base class `Vehicle` represents *all* vehicles—cars, trucks, boats, bicycles and so on. By contrast, derived class `Car` represents a smaller, more specific subset of vehicles.

Inheritance relationships form treelike hierarchical structures (Figs. 11.2 and 11.3). A base class exists in a hierarchical relationship with its derived classes. When classes participate in inheritance relationships, they become “affiliated” with other classes. A class becomes either a base class, supplying members to other classes, or a derived class, inheriting its members from another class. Sometimes, a class is *both* a base and a derived class. Let us develop a sample class hierarchy, also called an **inheritance hierarchy** (Fig. 11.2). The UML class diagram of Fig. 11.2 shows a university community that has many types of members, including employees, students and alumni. Employees are either faculty members or staff members. Faculty members are either administrators (such as deans and department chairpersons) or teachers. The hierarchy could contain many other classes. For example, students can be graduate or undergraduate students. Undergraduate students can be freshmen, sophomores, juniors or seniors.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_478_0.png)

**Fig. 11.2** | Inheritance hierarchy UML class diagram for university CommunityMembers.

Each arrow with a hollow triangular arrowhead in the hierarchy diagram represents an is-a relationship. As we follow the arrows, we can state, for instance, that “an Employee is a CommunityMember” and “a Teacher is a faculty member.” CommunityMember is the direct base class of Employee, Student and Alumnus and is an indirect base class of all the other classes in the diagram. Starting from the bottom, you can follow the arrows and apply the is-a relationship up to the topmost base class. For example, an Administrator is a Faculty member, is an Employee and is a CommunityMember.

Now consider the Shape hierarchy in Fig. 11.3, which begins with base class Shape. This class is extended by derived classes TwoDimensionalShape and ThreeDimensionalShape. A TwoDimensionalShape is either a TwoDimensionalShape or a ThreeDimensionalShape. The third level of this hierarchy contains specific TwoDimensionalShapes and ThreeDimensionalShapes. We can follow the arrows from the bottom to the topmost base class in this hierarchy to identify the is-a relationships. For instance, a Triangle is a TwoDimensionalShape and is a Shape, while a Sphere is a ThreeDimensionalShape and is a Shape. This hierarchy could contain many other classes. For example, ellipses and trapezoids also are TwoDimensionalShapes.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_478_1.png)

**Fig. 11.3** | UML class diagram showing an inheritance hierarchy for Shapes.
