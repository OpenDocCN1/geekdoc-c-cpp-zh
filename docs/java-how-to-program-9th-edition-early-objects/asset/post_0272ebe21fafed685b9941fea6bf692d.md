
which in turn calls Object's constructor. Class Object's constructor has an empty body, so it immediately returns control to CommissionEmployee's constructor, which then initializes the CommissionEmployee private instance variables that are part of the BasePlusCommissionEmployee object. When CommissionEmployee's constructor completes execution, it returns control to BasePlusCommissionEmployee's constructor, which initializes the BasePlusCommissionEmployee object's baseSalary.

> **Software Engineering Observation 9.6**
> Java ensures that even if a constructor does not assign a value to an instance variable, the variable is still initialized to its default value (e.g., 0 for primitive numeric types, false for booleans, null for references).

## 9.6 Software Engineering with Inheritance

When you extend a class, the new class inherits the superclass's members—though the private superclass members are hidden in the new class. You can customize the new class to meet your needs by including additional members and by overriding superclass members. Doing this does not require the subclass programmer to change (or even have access to) the superclass's source code. Java simply requires access to the superclass's .class file so it can compile and execute any program that uses or extends the superclass. This powerful capability is attractive to independent software vendors (ISVs), who can develop proprietary classes for sale or license and make them available to users in bytecode format. Users then can derive new classes from these library classes rapidly and without accessing the ISVs' proprietary source code.

> **Software Engineering Observation 9.7**
> Although inheriting from a class does not require access to the class's source code, developers often insist on seeing the source code to understand how the class is implemented. Developers in industry want to ensure that they're extending a solid class—sometimes, a class that performs well is and implemented robustly and securely.

It's sometimes difficult to appreciate the scope of the problems faced by designers who work on large-scale software projects. People experienced with such projects say that effective software reuse improves the software-development process. Object-oriented programming facilitates software reuse, often significantly shortening development time.

The availability of substantial and useful class libraries delivers the maximum benefits of software reuse through inheritance. The standard class Java libraries that are shipped with Java tend to be rather general purpose, encouraging broad software reuse. Many other class libraries exist.

Reading subclass declarations can be confusing, because inherited members are not declared explicitly in the subclasses but are nevertheless present in them. A similar problem exists in documenting subclass members.

> **Software Engineering Observation 9.8**
> At the design stage in an object-oriented system, you'll often find that certain classes are closely related. You should "factor out" common instance variables and methods and place them in a superclass. Then use inheritance to develop subclasses, specializing them with capabilities beyond those inherited from the superclass.

> **Software Engineering Observation 9.9**
> Declaring a subclass does not affect its superclass's source code. Inheritance preserves the integrity of the superclass.

> **Software Engineering Observation 9.10**
> Developers of object-oriented systems should avoid class proliferation. Such proliferation creates management problems and can hinder software reusability, because in a huge class library it becomes difficult to locate the most appropriate classes. The alternative is to create fewer classes that provide more substantial functionality, but such classes might prove cumbersome.

## 9.7 Class Object

As we discussed earlier in this chapter, all classes in Java inherit directly or indirectly from the Object class (package java.lang), so its 11 methods (some are overloaded) are inherited by all other classes. Figure 9.12 summarizes Object’s methods. We discuss several Object methods throughout this book (as indicated in Fig. 9.12).

| Method | Description |
| :--- | :--- |
| clone | This protected method, which takes no arguments and returns an Object reference, makes a copy of the object on which it’s called. The default implementation performs a so-called **shallow copy**—instance-variable values in one object are copied into another object of the same type. For reference types, only the references are copied. A typical overridden clone method’s implementation would perform a **deep copy** that creates a new object for each reference-type instance variable. Implementing clone correctly is difficult. For this reason, its use is discouraged. Many industry experts suggest that object serialization should be used instead. We discuss object serialization in Chapter 17, Files, Streams and Object Serialization. |
| equals | This method compares two objects for equality and returns true if they’re equal and false otherwise. The method takes any Object as an argument. When objects of a particular class must be compared for equality, the class should override method equals to compare the **contents** of the two objects. For the requirements of implementing this method, refer to the method’s documentation at download.oracle.com/javase/6/docs/api/java/lang/Object.html#equals(java.lang.Object). The default equals implementation uses operator == to determine whether two references refer to the **same object** in memory. Section 16.3.3 describes class String’s equals method and differentiates between comparing String objects with == and with equals. |
| finalize | This protected method (introduced in Section 8.10) is called by the garbage collector to perform termination housekeeping on an object just before the garbage collector reclaims the object’s memory. Recall that it’s unclear whether or when method finalize will be called. For this reason, most programmers should avoid method finalize. |
| getClass | Every object in Java knows its own type at execution time. Method getClass (used in Sections 10.5, 14.5 and 24.3) returns an object of class Class (package java.lang) that contains information about the object's type, such as its class name (returned by Class method getName). |
| hashCode | Hashcodes are int values that are useful for high-speed storage and retrieval of information stored in a data structure that's known as a hashtable (discussed in Section 20.11). This method is also called as part of class Object's default toString method implementation. |
| wait, notify, notifyAll, toString | Methods notify, notifyAll and the three overloaded versions of wait are related to multithreading, which is discussed in Chapter 26. This method (introduced in Section 9.4.1) returns a String representation of an object. The default implementation of this method returns the package name and class name of the object's class followed by a hexadecimal representation of the value returned by the object's hashCode method. |

Fig. 9.12 | Object methods. (Part 1 of 2).

Fig. 9.12 | Object methods. (Part 2 of 2).

Recall from Chapter 7 that arrays are objects. As a result, like all other objects, arrays inherit the members of class Object. Every array has an overridden clone method that copies the array. However, if the array stores references to objects, the objects are not copied—a shallow copy is performed.

## 9.8 (Optional) GUI and Graphics Case Study: Displaying Text and Images Using Labels

Programs often use labels when they need to display information or instructions to the user in a graphical user interface. Labels are a convenient way of displaying GUI components on the screen and keeping the user informed about the current state of the program. In Java, an object of class JLabel (from package javax.swing) can display text, an image or both. The example in Fig. 9.13 demonstrates several JLabel features, including a plain text label, an image label and a label with both text and an image.

Lines 3–6 import the classes we need to display JLabels. BorderLayout from package java.awt contains constants that specify where we can place GUI components in the Frame. Class ImageIcon represents an image that can be displayed on a JLabel, and class JFrame represents the window that will contain all the labels.

```
1 // Fig. 9.13: LabelDemo.java
2 // Demonstrates the use of labels.
3
4 import java.awt.BorderLayout;
5 import javax.swing.ImageIcon;
6 import javax.swing.JLabel;
7 import javax.swing.JFrame;
```

Fig. 9.13 | JLabel with text and images. (Part 1 of 2).
