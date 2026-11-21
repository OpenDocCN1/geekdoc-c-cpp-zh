
real-life class named StateInTheUnitedStates. Name some real-life attributes of this class that are static attributes and instance attributes. Create another example of a real-life class and discuss what its static and instance members might be.

- 2. Most people's paychecks were once produced by hand, but yours probably is produced by a computer or deposited into an account electronically. Likewise, most grocery store checkers once keyed item prices into the cash register, but your groceries now are most likely scanned. Police officers who used to direct traffic at major urban intersections have been replaced by computers. What other tasks do people perform that you think would be better handled by a computer? Are there any tasks that you hope never become computerized?

- 3. If you are completing all the programming exercises in this book, you can see how much work goes into a full-blown professional program. How would you feel if someone copied your work without compensating you? Investigate the magnitude of software piracy in our society. What are the penalties for illegally copying software? Are there circumstances under which it is acceptable to copy a program? If a friend asked you to make a copy of a program for him, would you? What do you suggest we do about this problem, if anything?

## Introduction to Inheritance

- In this chapter you will:
  - Learn about inheritance
  - Extend classes
  - Use the `protected` access specifier
  - Override base class methods
  - Understand how a derived class object “is an” instance of the base class
  - Learn about the `Object` class
  - Work with base class constructors
  - Create and use abstract classes
  - Create and use interfaces
  - Use extension methods
  - Recognize inheritance in GUI applications and understand the benefits of inheritance

### Understanding Inheritance

Understanding classes helps you organize objects in real life. Understanding inheritance helps you organize them more precisely. If you have never heard of a Braford, for example, you would have a hard time forming a picture of one in your mind. When you learn that a Braford is an animal, you gain some understanding of what it must be like. That understanding grows when you learn it is a mammal, and the understanding is almost complete when you learn it is a cow. When you learn that a Braford is a cow, you understand it has many characteristics that are common to all cows. To identify a Braford, you must learn only relatively minor details—its color or markings, for example. Most of a Braford’s characteristics, however, derive from its membership in a particular hierarchy of classes: animal, mammal, and cow.

All object-oriented programming languages make use of inheritance for the same reasons—to organize the objects programs use, and to make new objects easier to understand based on your knowledge of their inherited traits. In this chapter, you will learn to make use of inheritance with your C# objects.

Inheritance is the principle that you can apply your knowledge of a general category to more specific objects. You are familiar with the concept of inheritance from all sorts of situations. When you use the term inheritance, you might think of genetic inheritance. You know from biology that your blood type and eye color are the products of inherited genes. You can say that many other facts about you (your attributes) are inherited. Similarly, you often can attribute your behaviors to inheritance; for example, the way you handle money might be similar to the way your grandmother handles it, and your gait might be the same as your father’s—so your methods are inherited, too.

You also might choose to own plants and animals based on their inherited attributes. You plant impatiens next to your house because they thrive in the shade; you adopt a poodle because you know poodles do not shed. Every plant and pet has slightly different characteristics, but within a species, you can count on many consistent inherited attributes and behaviors. In other words, you can reuse the knowledge you gain about general categories and apply it to more specific categories. Similarly, the classes you create in object-oriented programming languages can inherit data and methods from existing classes. When you create a class by making it inherit from another class, you are provided with data fields and methods automatically; you can reuse fields and methods that are already written and tested.

You already know how to create classes and how to instantiate objects from those classes. For example, consider the Employee class in Figure 10-1. The class contains two data fields, empNum and empSal, as well as properties that contain accessors for each field and a method that creates an Employee greeting.

```csharp
class Employee
{
 private int empNum;
 private double empSal;
 public int EmpNum
 {
 get
 {
 return empNum;
 }
 set
 {
 empNum = value;
 }
 }
 public double EmpSal
 {
 get
 {
 return empSal;
 }
 set
 {
 empSal = value;
 }
 }
 public string GetGreeting()
 {
 string greeting = "Hello. I am employee #" + EmpNum;
 return greeting;
 }
}
```

Figure 10-1 An Employee class

After you create the Employee class, you can create specific Employee objects, as in the following:

```csharp
Employee receptionist = new Employee();
Employee deliveryPerson = new Employee();
```

These Employee objects can eventually possess different numbers and salaries, but because they are Employee objects, you know that each possesses some number and salary.

Suppose you hire a new type of Employee who earns a commission as well as a salary. You can create a class with a name such as CommissionEmployee, and provide this class with three fields (empNum, empSal, and commissionRate), three properties (with accessors to get and set each of the three fields), and a greeting method. However, this work would duplicate much of the work that you already have done for the Employee class. The wise and efficient alternative is to create the class CommissionEmployee so it inherits all the attributes and methods of Employee. Then, you can add just the single field and properties with two accessors that are additions within CommissionEmployee objects. Figure 10-2 depicts these relationships.

In class diagrams, the convention is to provide three sections for the class name, its data, and its methods, respectively. The upward-pointing arrow between the classes in Figure 10-2 indicates that the class on the bottom inherits from the one on the top. Using an arrow in this way is conventional in Unified Modeling Language (UML) diagrams, which are graphical tools that programmers and analysts use to describe systems.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_453_0.png)

Figure 10-2 CommissionEmployee inherits from Employee

When you use inheritance to create the CommissionEmployee class, you acquire the following benefits:

- You save time, because you need not re-create the Employee fields, properties, and methods.
- You reduce the chance of errors, because the Employee properties and methods have already been used and tested.
- You make it easier for anyone who has used the Employee class to understand the CommissionEmployee class because such users can concentrate on the new features only.

The ability to use inheritance makes programs easier to write, easier to understand, and less prone to errors. Imagine that besides CommissionEmployee, you want to create several other specific Employee classes (perhaps PartTimeEmployee, including a field for hours worked, or DismissedEmployee, including a reason for dismissal). By using inheritance, you can develop each new class correctly and more quickly.

### Understanding Inheritance Terminology

A class that is used as a basis for inheritance, like Employee, is called a **base class**. When you create a class that inherits from a base class (such as CommissionEmployee), it is a **derived class** or **extended class**. When presented with two classes that have a parent-child relationship, you can tell which class is the base class and which is the derived class by using the two classes in a sentence with the phrase “is a.” A derived class always “is a” case or instance of the more general base class. For example, a Tree class may be a base class to an Evergreen class. Every Evergreen “is a” Tree; however, it is not true that every Tree is an Evergreen. Thus, Tree is the base class and Evergreen is the derived class. Similarly, a CommissionEmployee “is an” Employee—not always the other way around—so Employee is the base class and CommissionEmployee is derived.

You can use the terms **superclass** and **subclass** as synonyms for base class and derived class. Thus, Evergreen can be called a subclass of the Tree superclass. You also can use the terms **parent class** and **child class**. A CommissionEmployee is a child to the Employee parent. Use the pair of terms with which you are most comfortable; all of these terms will be used interchangeably in this book.

As an alternative way to discover which of two classes is the base class and which is the derived class, you can try saying the two class names together (although this technique might not work with every superclass-subclass pair). When people say their names together in the English language, they state the more specific name before the all-encompassing family name, such as “Ginny Kroening.” Similarly, with classes, the order that “makes more sense” is the child-parent order. Thus, because “Evergreen Tree” makes more sense than “Tree Evergreen,” you can deduce that Evergreen is the child class.

Finally, you usually can distinguish base classes from their derived classes by size. A derived class is larger than a base class, in the sense that it usually has additional fields and methods. A derived class description may look small, but any subclass contains all of its superclass’s fields and methods as well as its own more specific fields and methods.

> In part, the concept of class inheritance is useful because it makes class code reusable. However, you do not use inheritance simply to save work. When properly used, inheritance always involves a general-to-specific relationship.

> It also is convenient to think of a derived class as building upon its base class by providing the “adjectives” or additional descriptive terms for the “noun.” Frequently, the names of derived classes are formed in this way, as in CommissionEmployee.

> Do not think of a subclass as a “subset” of another class—in other words, possessing only parts of its superclass. In fact, a derived class contains everything in the superclass, plus any new attributes and methods.
