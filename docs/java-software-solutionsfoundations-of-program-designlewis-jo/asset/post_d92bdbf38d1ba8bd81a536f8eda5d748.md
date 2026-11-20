
## LISTING 7.5 continued

```
Student john = new Student ("John", "Smith", jHome, school);

Address mHome = new Address ("123 Main Street", "Euclid", "OH",
44132);
Student marsha = new Student ("Marsha", "Jones", mHome, school);
System.out.println (john);
System.out.println ();
System.out.println (marsha);
}
```

## OUTPUT

John Smith
Home Address:
21 Jump Street
Lynchburg, VA 24551
School Address:
800 Lancaster Ave.
Villanova, PA 19085

Marsha Jones
Home Address:
123 Main Street
Euclid, OH 44132
School Address:
800 Lancaster Ave.
Villanova, PA 19085

## LISTING 7.6

```
//////////////////////////////////////////////////////////
// Student.java Author: Lewis/Loftus
//
// Represents a college student.
//////////////////////////////////////////////////////////
public class Student
{
private String firstName, lastName;
private Address homeAddress, schoolAddress;
```

## LISTING 7.6 continued

```
//--------------------------------------------------------------
//  Constructor: Sets up this student with the specified values.
//--------------------------------------------------------------
public Student (String first, String last, Address home,
                 Address school)
{
   firstName = first;
   lastName = last;
   homeAddress = home;
   schoolAddress = school;
}

//--------------------------------------------------------------
//  Returns a string description of this Student object.
//--------------------------------------------------------------
public String toString()
{
   String result;

   result = firstName + " " + lastName + "\n";
   result += "Home Address:\n" + homeAddress + "\n";
   result += "School Address:\n" + schoolAddress;

   return result;
}
}
```

The Address class is shown in Listing 7.7. It represents a street address. Note that nothing about the Address class indicates that it is part of a Student object. The Address class is kept generic by design and therefore could be used in any situation in which a street address is needed.

## LISTING 7.7

```
//********************************************************************
//  Address.java       Author: Lewis/Loftus
//  Represents a street address.
//********************************************************************

public class Address
{
```

## LISTING 7.7 continued

```
private String streetAddress, city, state;
private long zipCode;

//--------------------------------------------------
// Constructor: Sets up this address with the specified data.
//--------------------------------------------------
public Address (String street, String town, String st, long zip)
{
    streetAddress = street;
    city = town;
    state = st;
    zipCode = zip;
}

//--------------------------------------------------
// Returns a description of this Address object.
//--------------------------------------------------
public String toString()
{
    String result;

    result = streetAddress + "\n";
    result += city + ", " + state + " " + zipCode;

    return result;
}
}
```

The more complex an object, the more likely it will need to be represented as an aggregate object. In UML, aggregation is represented by a connection between two classes, with an open diamond at the end near the class that is the aggregate. Figure 7.2 shows a UML class diagram for the StudentBody program.

Note that in previous UML model examples and in Figure 7.2, strings are not represented as separate classes with aggregation relationships, though technically they could be. Strings are so fundamental to programming that often they are represented as though they were a primitive type in a UML diagram.

## The this Reference

Before we leave the topic of relationships among classes, we should examine another special reference used in Java programs called the this reference. The word this is a reserved word in Java. It allows an object to refer to itself. As we have discussed, a nonstatic method is invoked through (or by) a particular object or class. Inside that method, the `this` reference can be used to refer to the currently executing object.

For example, in a class called ChessPiece there could be a method called move, which could contain the following line:

```
if (this.position == piece2.position)
result = false;
```

In this situation, the `this` reference is being used to clarify which position is being referenced. The `this` reference refers to the object through which the method was invoked. So when the following line is used to invoke the method, the `this` reference refers to bishop1:

```
bishop1.move();
```

However, when a different object is used to invoke the method, the `this` reference refers to that object. Therefore, when the following invocation is used, the `this` reference in the move method refers to bishop2:

```
bishop2.move();
```

Often, the this reference is used to distinguish the parameters of a constructor from their corresponding instance variables with the same names. For example, the constructor of the Account class was presented in Chapter 4 as follows:

```
public Account (String owner, long account, double initial)
{
    name = owner;
    acctNumber = account;
    balance = initial;
}
```

When writing this constructor, we deliberately came up with different names for the parameters to distinguish them from the instance variables name, acctNumber, and balance. This distinction is arbitrary. The constructor could have been written as follows using the this reference:

```
public Account (String name, long acctNumber, double balance)
{
    this.name = name;
    this.acctNumber = acctNumber;
    this.balance = balance;
}
```

In this version of the constructor, the this reference specifically refers to the instance variables of the object. The variables on the right-hand side of the assignment statements refer to the formal parameters. This approach eliminates the need to come up with different yet equivalent names. This situation sometimes occurs in other methods but comes up often in constructors.

- SR 7.10 Describe a dependency relationship between two classes.
- SR 7.11 Explain how a class can have an association with itself.
- SR 7.12 What is an aggregate object?
- SR 7.13 What does the this reference refer to?

## 7.5 Interfaces

We've used the term interface to refer to the set of public methods through which we can interact with an object. That definition is consistent with our use of it in this section, but now we are going to formalize this concept using a particular language construct in Java.

## LISTING 7.8

```
//*********************************************************
// Complexity.java  Author: Lewis/Loftus
//
// Represents the interface for an object that can be assigned an
// explicit complexity.
//*********************************************************

public interface Complexity
{
   public void setComplexity (int complexity);
   public int getComplexity();
}
```

> **KEY CONCEPT**
> 
> An interface is a collection of abstract methods and therefore cannot be instantiated.

A Java *interface* is a collection of constants and abstract methods. An *abstract method* is a method that does not have an implementation. That is, there is no body of code defined for an abstract method. The header of the method, including its parameter list, is simply followed by a semicolon. An interface cannot be instantiated.

Listing 7.8 shows an interface called *Complexity*. It contains two abstract methods: *setComplexity* and *getComplexity*.

An abstract method can be preceded by the reserved word *abstract*, though in interfaces it usually is not. Methods in interfaces have public visibility by default.

A class *implements* an interface by providing method implementations for each of the abstract methods defined in the interface. A class that implements an interface uses the reserved word *implements* followed by the interface name in the class header. If a class asserts that it implements a particular interface, it must provide a definition for all methods in the interface. The compiler will produce errors if any of the methods in the interface are not given a definition in the class.

The *Question* class, shown in Listing 7.9, implements the *Complexity* interface. Both the *setComplexity* and *getComplexity* methods are implemented. They must be declared with the same signatures as their abstract counterparts in the interface. In the *Question* class, the methods are defined simply to set or return a numeric value representing the complexity level of the question that the object represents.

Note that the *Question* class also implements additional methods that are not part of the *Complexity* interface. Specifically, it defines methods called *getQuestion*, *getAnswer*, *answerCorrect*, and *toString*, which have nothing to do with the interface. The interface guarantees that the class implements certain methods,
