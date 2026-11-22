
## Listing 12: Vehicle Class and its Car Subclass

```java
class Vehicle
{
    public void start()
    {
        System.out.println("Starting a vehicle");
    }
}
class Car extends Vehicle
{
    public void drive()
    {
        System.out.println("Driving a Car");
    }
}
```

In Listing 12, you have created the Vehicle class, which contains the start() method, and a subclass, Car, which contains the drive() method. Let's create a new class, Aircraft, which contains the fly() method. The Aircraft class extends the Vehicle class, as shown in Listing 13 (you can find the Aircraft.java file on the CD in the code\chapter1 folder):

## Listing 13: Showing the Aircraft Class

```java
class Aircraft extends Vehicle
{
    public void fly()
    {
        System.out.println("Flying a plane");
    }
}
```

Listing 13 shows the Aircraft class that is derived from the Vehicle class. Figure 17 shows the hierarchy of this inheritance relationship:

![](img/f9857ae7ef08568f471b41c07cb64954_28_0.png)

### Figure 17: Representing the Inheritance Hierarchy

Figure 17 displays the inheritance hierarchy of the hierarchical inheritance relationship. To understand the implementation of the hierarchical inheritance relationship, let's create the Heir_inh class, which implements this type of relationship, as shown in Listing 14 (you can find the Heir_inh.java file on the CD in the code\chapter1 folder):

## Listing 14: Showing the Heir_inh Class

```java
public class Heir_inh {
    public static void main(String[] args)
    {
        Car c = new Car();
        c.start();
        c.drive();
        System.out.println();
        Aircraft j = new Aircraft();
        j.start();
        j.fly();
    }
}
```

Listing 14 shows the creation of the instances of the Car and Aircraft classes. Figure 18 shows the output of the Heir_inh class:

![](img/f9857ae7ef08568f471b41c07cb64954_29_0.png)

### Figure 18: Executing the Heir_inh.java File

## Implementing Multilevel Inheritance

To understand multilevel inheritance, take the example of a class, Maruti, which is derived from the Car class, which in turn is derived from the Vehicle class. This type of relationship is called multilevel inheritance. Figure 19 shows multilevel inheritance:

![](img/f9857ae7ef08568f471b41c07cb64954_29_1.png)

### Figure 19: Representing the Multilevel Inheritance

Figure 19 shows multilevel inheritance. Here, the Car class is derived from the Vehicle class and the Maruti class is derived from the Car class.

It is possible to implement multilevel inheritance in Java. Consider Listing 14, where you have created the Vehicle class and its subclass Car. Here, let’s create a new class Maruti, which is the subclass of the Car class. Listing 15 shows the declaration of the Maruti class, which extends the Car class and adds the own() method (you can find the Maruti.java file on the CD in the code\chapter 1 folder):

## Listing 15: Showing the Maruti Subclass of the Car Class

```java
class Maruti extends Car
{
    public void own()
    {
        System.out.println("Owning a Maruti");
    }
}
```

In Listing 15, the Maruti class is created from the Car superclass and contains the own() method. The inheritance relationship between the Vehicle, Car, and Maruti classes form the inheritance hierarchy, as shown in Figure 20:

![](img/f9857ae7ef08568f471b41c07cb64954_30_0.png)

### Figure 20: Representing the Inheritance Hierarchy among the Vehicle, Car, and Maruti Classes

Figure 20 shows the inheritance hierarchy of the Vehicle, Car, and Maruti classes, where the Car class is the subclass of the Vehicle class and the Maruti class is the subclass of the Car class.

In Listing 16, the Multi_inh class is declared, which creates the instance of the Maruti class (you can find the Multi_inh.java file on the CD in the code/chapter 1 folder):

## Listing 16: Showing the Multi_inh Class

```java
public class Multi_inh {
    public static void main(String[] args) {
        System.out.println("Creating a car...");
        Maruti c = new Maruti();
        c.start();
        c.drive();
        c.own();
        System.out.println();
    }
}
```

In Listing 16, the Multi_inh class creates the instance of the derived class (Maruti) and then invokes the methods of the Car and Vehicle superclasses. Figure 21 shows the output when the Multi_inh class is compiled and executed:

![](img/f9857ae7ef08568f471b41c07cb64954_31_0.png)

### Figure 21: Executing the Multi_inh Class

Figure 21 displays the output of the Multi_inh class. In Figure 21, the methods of the Vehicle and Car classes are executed by the object of the Maruti class.

Remember, Java does not support multiple inheritance, wherein a base class can extend more than one superclass at a time but a Java class may inherit more than one interface. In this section, you will learn about the general concept of multiple inheritance to completely understand the concept of inheritance.

## Understanding Multiple Inheritance

Multiple inheritance allows a class to inherit methods and attributes of more than one subclass. In order to completely understand the concept of multiple inheritance, let's consider an example of an Art Student class which inherits the behavior and methods of the Student and Art class respectively, as shown in Figure 22:

![](img/f9857ae7ef08568f471b41c07cb64954_31_1.png)

### Figure 22: Demonstrating the Multiple Inheritance

You should remember that Java programming language does not support multiple inheritance. Examples of programming languages that supports multiple inheritance are C++, Eiffel, Perl, Perl6, and Python.

Let's revise all you have learned in this chapter in the next section.

## Summary

This chapter discussed OOP concepts in detail that allows you to manage your code into units called classes. OOP allows you to properly correlate the real world problems with the classes and objects or OOP. Then, you explored use of the access specifiers, namely public, private, protected, and default, in controlling the accessibility of the class members. The concept of inheritance is explained in detail in this chapter that allows you to make use of the code already written in the existing classes; thereby saving your time and effort of coding classes. Lastly, you explored the types of inheritance in this chapter.

## Review Questions

Here let's answer the following types of questions:

- True or False
- Multiple Choice
- Short Answers
- Debugging
- Programs

### True or False

State True or False for the following:

- 1. Java does not contain the struct and union data type. True
- 2. Java permits multiple inheritance. False
- 3. The private attributes of a superclass can be inherited in a subclass. False
- 4. Protected members of a class can be inherited by the subclasses outside a package. False
- 5. The public members of a superclass cannot be inherited in any class outside a package. False
- 6. The default members of a class can be inherited by a subclass outside the package. False
- 7. The private method of a superclass can be overridden in the subclass. False
- 8. Java provides multiple interface inheritance. True
- 9. Multiple inheritance allows a class to inherit methods and attributes of more than one subclass. True
- 10. You declare a class using the struct keyword. True
- 11. A class can be declared with the protected access specifier. False

### Multiple Choice Questions

**Q1.** Which of the following is the correct syntax of declaring an instance of a class?
A. Class_name object_name
B. Class_name object_name;
C. Object_name class_name
D. Object_name class_name;

Ans. Option B is correct.

**Q2.** Which of the following access specifier can protect a field to be accessed in the subclass?
A. public
B. protected
C. private
D. default

Ans. Option C is correct.

**Q3.** Which of the following forms of inheritance are supported in Java?
A. Single B. Multiple
C. Hierarchical D. Multilevel

**Ans.** Options A, C and D are correct.

**Q4.** Which of the following members can be inherited?
A. public B. protected
C. Only A D. Only B
E. Both A and B F. None of the above

**Ans.** Option E is correct.

**Q5.** A private member:
A. Can be inherited B. Cannot be inherited
C. Can't say

**Ans.** Option B is correct.

**Q6.** Consider the following program:

```java
class S
{
public void display()
{
System.out.println ("Hello from Super class");
}
}
class Sb extends S
{
public static void main(String s[])
{
Sb obj = new Sb();
obj.display();
}
}
```

**What is the result when the preceding program is compiled and executed?**
A. The program will not compile
B. The program will compile but not execute
C. The program will execute successfully and print Hello from Super class
D. None of the above

**Ans.** Option C is correct.

### Short Answer Questions

**Q1. What do you mean by OOP?**
**Ans.** OOP is a technique that allows you to implement that famous programming dictum: divide and conquer. The idea behind OOP is to encapsulate private data and methods into objects, thereby making each object semiautonomous, and enclose the data and methods in a way that prevents them from cluttering the general namespace.
