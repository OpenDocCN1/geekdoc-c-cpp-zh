
![](img/1efaab5d34a978460f04ec9facb45c1a_192_0.png)

FIGURE 4.4 A UML class diagram showing the classes involved in the RollingDice program

> **KEY CONCEPT**
> A UML class diagram helps us visualize the contents of and relationships among the classes of a program.

In a UML diagram, each class is represented as a rectangle, possibly containing three sections to show the class name, its attributes (data), and its operations (methods). Figure 4.4 shows a class diagram containing the classes of the RollingDice program.

The arrow connecting the RollingDice and Die classes in Figure 4.4 indicates that a relationship exists between the classes. A dotted arrow indicates that one class *uses* the methods of the other class. Other types of object-oriented relationships between classes are shown with different types of connecting lines and arrows. We’ll discuss these other relationships as we explore the appropriate topics in the book.

Keep in mind that UML is not designed specifically for Java programmers. It is intended to be language independent. Therefore the syntax used in a UML diagram is not necessarily the same as Java. For example, the type of a variable is shown after the variable name, separated by a colon. Return types of methods are shown the same way.

UML diagrams are versatile. We can include whatever appropriate information is desired, depending on the goal of a particular diagram. We might leave out the data and method sections of a class, for instance, if those details aren’t relevant for a particular diagram.

UML diagrams allow you to visualize a program’s design. As our programs get larger, made up of more and more classes, these visualizations become increasingly helpful. We will explore new aspects of UML diagrams as the situation dictates.

## SELF-REVIEW QUESTIONS (see answers in Appendix N)

- SR 4.5 What is the difference between an object and a class?
- SR 4.6 Describe the instance data of the Die class.
- SR 4.7 Which of the methods defined for the Die class can change the state of a Die object—that is, which of the methods assign values to the instance data?
- SR 4.8 What happens when you pass an object to a print or println method?
- SR 4.9 What is the scope of a variable?
- SR 4.10 What are UML diagrams designed to do?

## 4.3 Encapsulation

We mentioned in our overview of object-oriented concepts in Chapter 1 that an object should be self-governing. That is, the instance data of an object should be modified only by that object. For example, the methods of the Die class should be solely responsible for changing the value of the faceValue variable. We should make it difficult, if not impossible, for code outside of a class to “reach in” and change the value of a variable that is declared inside that class. This characteristic is called encapsulation.

An object should be encapsulated from the rest of the system. It should interact with other parts of a program only through the specific set of methods that define the services that object provides. These methods define the interface between that object and the program that uses it.

> **KEY CONCEPT**
> An object should be encapsulated, guarding its data from inappropriate access.

Encapsulation is depicted graphically in Figure 4.5. The code that uses an object, sometimes called the client of an object, should not be allowed to access variables directly. The client should call an object’s methods, and those methods then interact with the data encapsulated within the object. For example, the main method in the RollingDice program calls the roll method of the Die objects. The main method should not (and in fact cannot) access the faceValue variable directly.

![](img/1efaab5d34a978460f04ec9facb45c1a_193_0.png)

FIGURE 4.5 A client interacting with the methods of an object

In Java, we accomplish object encapsulation using modifiers. A modifier is a Java reserved word that is used to specify particular characteristics of a programming language construct. In Chapter 2 we discussed the final modifier, which is used to declare a constant. Java has several modifiers that can be used in various ways. Some modifiers can be used together, but some combinations are invalid. We discuss various Java modifiers at appropriate points throughout this book, and all of them are summarized in Appendix E.

### Visibility Modifiers

Some of the Java modifiers are called visibility modifiers because they control access to the members of a class. The reserved words public and private are visibility modifiers that can be applied to the variables and methods of a class. If a member of a class has public visibility, it can be directly referenced from outside of the object. If a member of a class has private visibility, it can be used anywhere inside the class definition but cannot be referenced externally. A third visibility modifier, protected, is relevant only in the context of inheritance. We discuss it in Chapter 9.

**KEY CONCEPT** Instance variables should be declared with private visibility to promote encapsulation.

Public variables violate encapsulation. They allow code external to the class in which the data is defined to reach in and access or modify the value of the data. Therefore, instance data should be defined with private visibility. Data that is declared as private can be accessed only by the methods of the class.

The visibility we apply to a method depends on the purpose of that method. Methods that provide services to the client must be declared with public visibility so that they can be invoked by the client. These methods are sometimes referred to as service methods. A private method cannot be invoked from outside the class. The only purpose of a private method is to help the other methods of the class do their job. Therefore they are sometimes referred to as support methods.

The table in Figure 4.6 summarizes the effects of public and private visibility on both variables and methods.

Giving constants public visibility is generally considered acceptable because, although their values can be accessed directly, they cannot be changed because they were declared using the final modifier. Keep in mind that encapsulation means that data values should not be able to be changed directly by another part of the code. Because constants, by definition, cannot be changed, the encapsulation issue is largely moot.

UML class diagrams can show the visibility of a class member by preceding it with a particular character. A member with public visibility is preceded by a plus sign (+), and a member with private visibility is preceded by a minus sign (-).

![](img/1efaab5d34a978460f04ec9facb45c1a_195_0.png)

FIGURE 4.6 The effects of public and private visibility

### Accessors and Mutators

> **KEY CONCEPT**
> Most objects contain accessor and mutator methods to allow the client to manage data in a controlled manner.

Because instance data is generally declared with private visibility, a class usually provides services to access and modify data values. A method such as getFaceValue is called an accessor method because it provides read-only access to a particular value. Likewise, a method such as setFaceValue is called a mutator method because it changes a particular value.

Generally, accessor method names have the form getX, where X is the value to which it provides access. Likewise, mutator method names have the form setX, where X is the value they are setting. Therefore these types of methods are sometimes referred to as “getters” and “setters.”

For example, if a class contains the instance variable height, it should also probably contain the methods getHeight and setHeight. Note that this naming convention capitalizes the first letter of the variable when used in the method names, which is consistent with how method names are written in general.

Some methods may provide accessor and/or mutator capabilities as a side effect of their primary purpose. For example, the roll method of the Die class changes the faceValue of the die and returns that new value as well. Note that the code of the roll method is careful to keep the face value of the die in the valid range (1 to MAX). Service methods must be carefully designed to permit only appropriate access and valid changes.

This points out a flaw in the design of the Die class. Note that there is no restriction on the setFaceValue method—a client could use it to set the die value to a number such as 20, which is outside the valid range. The code of the setFaceValue
