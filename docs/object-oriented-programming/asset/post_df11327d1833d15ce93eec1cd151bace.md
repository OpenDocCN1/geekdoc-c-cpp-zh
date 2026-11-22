
Let's learn about the classes in the following subsection.

## Classes

In OOP, classes provide a sort of `template` for objects. You use a class to create an object and then you can call the object’s methods from your code. In other words, objects are variables of type class. After defining a class, any number of objects belonging to that class can be declared.

A class is a collection of objects of similar type. For example, car, bike, and scooter are members of the vehicle class. The syntax for declaring an object of a class is:

```
class_name object_name;
```

Now considering the example of the vehicle class, the following code snippet declares the object of the vehicle class:

```
vehicle v;
```

In the preceding code snippet, the v object is declared of the vehicle class.

Java is pure OOP language, which implies that all the instructions in a Java program must be written inside the class. Class is a template to create Java programs consisting of attributes and methods. Attributes are the data member of the class, which are manipulated and accessed by the methods of the class. Unlike C and C++, methods in normal Java classes are defined at the time of its declaration. The class keyword is used to declare a class. Following syntax declares a class in Java:

```
class <class_name> // class declaration
{
    // declaring variables
    datatype <var_name1>;
    datatype <var_name2>;
    // defining methods
    return_type method_name (parameters)
    {
        //Method body
    }
}
```

In the preceding code snippet, only two variables or attributes, named <var_name1> and <var_name2>, are declared but you can create as many as required. In the same way, number of methods that are required to be used in a class depends on the requirement of the program. A Java class, which is the starting class of your program must contain the `main()` method as you need to call the class containing `main()` method, to execute the Java program.

Applets do not need main() methods. Applets are Java programs that can be included in Web pages.

Each object has its own copy of the instance variables declared in the class definition. Listing 1 shows how the objects are created in the ObjectDemo class (you can find the ObjectDemo.java file on the CD in the code\chapter 1 folder):

## Listing 1: Creating Objects

```
class ObjectDemo {
void show() {
System.out.println("An Example of object creation");
}
public static void main(String ar[]) {
ObjectDemo obj1,obj2;
obj1=new ObjectDemo();
obj2=new ObjectDemo();
obj1.show();
obj2.show();
}
}
```

In Listing 1, the ObjectDemo class is created with the show() method. Inside the main() method, the objects of the ObjectDemo class are created. First two reference variables obj1 and obj2 are created and then using the new keyword, the objects are instantiated and assigned to these reference variables. Finally, the show() method is invoked using the obj1 and obj2 objects. Figure 1 shows the output of Listing 1:

![](img/f9857ae7ef08568f471b41c07cb64954_15_0.png)

## Figure 1: Output of the ObjectDemo Program

In Figure 1, the show() method is invoked two times and the message An Example of Object Creation is displayed twice. Let's learn about data hiding and encapsulation in the next section.

## Data Hiding and Encapsulation

The concept of wrapping data and functions into a single unit is known as encapsulation. It is a mechanism that binds class members (variables and methods) together and prevents them from being accessed by other classes. The term data hiding implies that the data is not accessible by other classes and only the methods which are wrapped within the class can access it. The methods that serve as a mediator between the object's data and the program are known as member methods. Figure 2 shows the concept of data hiding:

![](img/f9857ae7ef08568f471b41c07cb64954_15_1.png)

## Figure 2: Displaying Data Hiding

In Figure 2, the data members are hidden from the other classes and thereby they can only access the member methods.

## Data Abstraction

The concept of representing important features without including the background details is known as abstraction. Abstraction is the mechanism by which you hide data that is not required by a user. The advantage of abstraction is that the user can work only with the required data and does not need to view unwanted data.

Let's take the example of the car to understand the concept of abstraction. As the owner of the car, you must know how to drive it. This obviously implies that you know about the various components of the car and how to use them. For example, you know that the accelerator pedal is used to increase the speed of the car and pressing the brake pedal stops it. To perform these simple actions, you just need to know how to use these components, and not how they function. Similarly, in OOP, you need to know about the specific classes or methods that are called to implement specific program logic, without knowing how these classes or methods work. This concept is known as abstraction.

Let's learn about inheritance in the next section.

## Inheritance

Inheritance is one of the OOP concepts by which a class acquires the properties of another class. A class that is inherited from another class is known as the subclass or derived class and the class from which the subclass is inherited is known as the superclass or the base class. The concept of inheritance supports hierarchical classification. Without inheritance, you need to define all the characteristics of each object explicitly. For example, a TabbyCat is a type of cat, which, in turn, belongs to the mammal class, which comes under the larger class, animal. Figure 3 shows the hierarchical tree of this example:

![](img/f9857ae7ef08568f471b41c07cb64954_16_0.png)

## Figure 3: Displaying Inheritance

Now, let's look at Figure 3 from the programming aspect. Here, the Animal class is a superclass and Mammal is the subclass or the derived class extending or inheriting all the attributes of the superclass Animal. In OOP, the inheritance concept facilitates reusability as you can append additional features in an existing class without modifying it by deriving a new class from the existing one. The subclass derived from the superclass contains the combined features of both classes.

Let's learn about Polymorphism in the next section.

## Polymorphism

The term polymorphism comes from two Greek words, poly, meaning many, and morphs, meaning forms. Therefore, polymorphism means many forms. In OOP, polymorphism allows you to perform various operations by using the same method. The behavior of an operation depends upon the types of data used in the operation.

For example, let's consider the operation of addition, which can be addition of two numbers or concatenation of two strings. In the first case, the operands are of int type, and in the second case, the operands are strings. The concept of using a single method name to perform different types of tasks is known as method overloading. Figure 4 shows that a single method, speed(), is used to handle different types of arguments.

![](img/f9857ae7ef08568f471b41c07cb64954_17_0.png)

## Figure 4: Displaying Polymorphism

In Figure 4, the speed() method of the Vehicle class is used in different forms in the Car, Bike, and Scooter classes. The objects of the respective class is passed as an argument to the speed() method. Moreover, it is important to note that polymorphism is extensively used in implementing inheritance.

## Dynamic Binding

The process of linking a method call to the executable code in response to the call is known as binding. The binding process exhibited at runtime is called dynamic binding. This means that when a method is called, the method call is bound to the method body during the runtime of the program. The Java compiler is not aware of the method to be invoked during compilation; therefore, the JVM invokes the relevant method during runtime. Hence, this is also called runtime polymorphism or dynamic binding.

Let's learn about message passing in the next subsection.

## Message Passing

An object-oriented program comprises a set of objects that communicate with each other. The following steps are involved in the process of programming in OOP:

- Create classes that define objects and their behaviors
- Create objects from class definitions
- Establish communication among objects

The one or more objects can communicate with one another by sending and receiving information. This process is similar to the way people pass messages to each other. A message for an object is a request for execution of a method. Then, the method is invoked which provides the desired result. Message passing involves specifying the name of the object, the name of the method, and the information to be sent. The following code snippet shows message passing:
