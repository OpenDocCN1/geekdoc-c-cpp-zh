
between package access and protected accesses of a member. If a member of a class has a package access, that member can be directly accessed in any class contained in that package, but not in any class that is not contained in that package even if a subclass is derived from the class containing that member and the subclass is not contained in that package. On the other hand if a member of a class is protected, that member can be directly accessed in any subclass even if the subclass is contained in a different package.

Consider the following class definition:

```
public class Rectangle
{
    double length;
    double width;

    public Rectangle()
    {
        length = 0;
        width = 0;
    }

    double area()
    {
        return length * width;
    }
    .
    .
    .
}
```

In this class definition, the data members length and width and the method area have package access.

## class Object

In Chapter 8, we defined the class Clock and later included the method toString to return the time as a string. When we included the method toString, we noted that every Java class (built-in or user-defined) is automatically provided the method toString. If a user-defined class does not provide its own definition of the method toString, then the default definition of the method toString is invoked. The methods print and println use the method toString to determine what to print. As shown in Chapter 8, the default definition of the method toString returns the class name followed by the hash code of the object. You might ask, where is the method toString defined?

The method toString comes from the Java class Object, and it is a public member of this class. In Java, if you define a class and do not use the reserved word extends to derive it from an existing class, then the class you define is automatically considered to be derived from the class Object. Therefore, the class Object directly or indirectly becomes the superclass of every class in Java. From this, it follows that the definition of the class Clock (previously given in Chapter 8):

```
public class Clock
{
    //Declare instance variables as given in Chapter 8
    //Definition of instance methods as given in Chapter 8
    //...
}
```

is, in fact, equivalent to the following:

```
public class Clock extends Object
{
    //Declare instance variables as given in Chapter 8
    //Definition of instance methods as given in Chapter 8
    //...
}
```

Using the mechanism of inheritance, every public member of the class Object can be overridden and/or invoked by every object of any class type. Table 10-1 describes some of the constructors and methods of the class Object.

## TABLE 10-1 Constructors and Methods of the class Object

| Method | Description |
|---|---|
| `public Object()` | //Constructor |
| `public String toString()` | //Method to return a string to describe the object |
| `public boolean equals(Object obj)` | //Method to determine if two objects are the same //Returns true if the invoking method and the object //specified by the parameter obj refer to the same memory space; //otherwise it returns false. |
| `protected Object clone()` | //Method to return a reference to a copy of the object invoking //this method |
| `protected void finalize()` | //The body of this method is invoked when the object goes out of scope. |

Because every Java class is directly or indirectly derived from the class Object, it follows from Table 10-1 that the method toString becomes a public member of every Java class. Therefore, if a class does not override this method, whenever this method is invoked, the method's default definition executes. As indicated previously, the default definition returns the class name followed by the hash code of the object as a string. Usually, every Java class overrides the method toString. The class String overrides it so that the string stored in the object is returned. The class Clock overrides it so that the string containing the time in the form hh:mm:ss is returned. Similarly, the class Person also overrides it.

The method equals is also a very useful method of the class Object. This method’s definition, as given in the class Object, determines whether the object invoking this method and the object passed as a parameter refer to the same memory space, that is, whether they point to data in the same memory space. The method equals determines whether the two objects are aliases. As in the case of the method toString, to implement its own needs, every user-defined class also usually overrides the method equals. For example, in the class Clock, in Chapter 8, the method equals was overridden to determine whether the instance variables (hr, min, and sec) of two Clock objects contained the same value. (You may review the definition of the method equals of the class Clock to see how this method may be written for a class.)

As usual, the default constructor is used to initialize an object. The method clone makes a copy of the object and returns a reference to the copy. However, the method clone makes only a memberwise (that is, field-by-field) copy of the object. In other words, the method clone provides a shallow copy of the data.

## Java Stream Classes

In Chapter 2, we used the class Scanner for inputting data from the standard input device. Chapter 3 described in detail how to perform input/output (I/O) using Java stream classes, such as FileReader and PrintWriter. In Java, stream classes are implemented using the inheritance mechanism, as shown in Figure 10-6.

![](img/385f0ac1812333f7bf8ea10e955cbe13_700_0.png)

FIGURE 10-6 Java stream classes hierarchy

From Figure 10-6, it follows that the classes Scanner, Reader, and Writer are derived from the class Object. The class InputStreamReader is derived from the class Reader, and the class FileReader is derived from the class InputStreamReader. Similarly, the class PrintWriter is derived from the class Writer.

## Polymorphism

Java allows us to treat an object of a subclass as an object of its superclass. In other words, a reference variable of a superclass type can point to an object of its subclass. There are situations when this feature of Java can be used to develop generic code for a variety of applications.

Consider the following statements. (The classes Person and PartTimeEmployee are as previously defined.)

```
Person name, nameRef;              //Line 1
PartTimeEmployee employee, employeeRef; //Line 2
name = new Person("John", "Blair");    //Line 3
employee = new PartTimeEmployee("Susan", "Johnson",
                                    12.50, 45);   //Line 4
```

The statement in Line 1 declares name and nameRef to be reference variables of type Person. Similarly, the statement in Line 2 declares employee and employeeRef to be reference variables of type PartTimeEmployee. The statement in Line 3 instantiates the object name and the statement in Line 4 instantiates the object employee.

Now consider the following statements:

```
nameRef = employee;              //Line 5
System.out.println("nameRef: " + nameRef); //Line 6
```

The statement in Line 5 makes nameRef point to the object employee. After the statement in Line 5 executes, the object nameRef is treated as an object of the class PartTimeEmployee. The statement in Line 6 outputs the value of the object nameRef. The output of the statement in Line 6 is:

nameRef: Susan Johnson's wages are: $562.5

Notice that even though nameRef is declared as a reference variable of type Person, when the program executes, the statement in Line 6 outputs the first name, the last name, and the wages of a PartTimeEmployee. This is because when the statement in Line 6 executes to output nameRef, the method toString of the class PartTimeEmployee executes, not the method toString of the class Person. This is called late binding, dynamic binding, or run-time binding; that is, the method that gets executed is determined at execution time, not at compile time.
