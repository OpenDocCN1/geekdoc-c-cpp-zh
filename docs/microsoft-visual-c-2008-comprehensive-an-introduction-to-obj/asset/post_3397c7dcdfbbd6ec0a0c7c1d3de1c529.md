
Object class contains a constructor, a destructor, and four public instance methods, as summarized in Table 8-1.

| Method | Explanation |
|---|---|
| Equals() | Determines whether two Object instances are equal |
| GetHashCode() | Gets a unique code for each object; useful in certain sorting and data management tasks |
| GetType() | Returns the type, or class, of an object |
| ToString() | Returns a String that represents the object |

> NOTE The Object class contains other nonpublic and noninstance (static) methods in addition to the four methods listed in Table 8-1. The C# documentation provides more details on these methods.

## USING THE Object CLASS'S GetType() METHOD

The GetType() method returns an object's type, or class. For example, if you have created an Employee object named someWorker, then the following statement displays Employee:

```
Console.WriteLine(someWorker.GetType());
```

## USING THE Object CLASS'S ToString() METHOD

The Object class methods are not very useful as they stand. For example, when you use the Object class's ToString() method with an object you create, it simply returns a string that holds the name of the class, just as GetType() does. That is, if someWorker is an Employee, then the following statement displays Employee:

```
Console.WriteLine(someWorker.ToString());
```

When you create a class such as Employee, you should override the Object class's ToString() method with your own, more useful version—perhaps one that returns an Employee's ID number, name, or combination of the two. Of course, you could create a differently named method to do the same thing—perhaps GetEmployeeIdentification() or ConvertEmployeeToString(). However, by naming your class method ToString(), you make the class easier for others to understand and use. Programmers know the ToString() method works with every object; when they use it with your objects, you can provide a useful set of information. Additionally, many C# built-in classes use the ToString() method; if you have named your method conventionally, those classes will use your version because it is more helpful than the generic one.

> NOTE If an object's class is defined in a namespace, then GetType() returns the composed name of the namespace, a dot, and the class name.

For example, you might create an Employee class ToString() method, as shown in Figure 8-20. This method assumes that EmpNum and Name are Employee properties with get accessors. The returned string will have a value such as “Employee: 234 Johnson”.

> A class's ToString() method is often a useful debugging aid.

```
public override string ToString()
{
   return(GetType() + ": " + EmpNum + " " + Name);
}
```

Figure 8-20 An Employee class ToString() method

> You have been using overridden versions of the ToString() method to format numeric output since Chapter 2.

### USING THE OBJECT CLASS'S Equals() METHOD AND GetHashCode() METHOD

> The Equals() method compares objects for equality. Referential equality occurs when two reference type objects refer to the same object.

The Object class's Equals() method returns true if two Objects have the same memory address—that is, if one object is a reference to the other and both are literally the same object. For example, you might write the following:
if (oneObject.Equals(anotherObject)) ...

Like the ToString() method, this method might not be useful to you in its original form. For example, you might prefer to think of two Employee objects as equal if their ID numbers or names are equal. You might want to override the Equals() method for any class you create if you anticipate that class clients will want to compare objects based on any of their field values.

If you override the Equals() method, it should meet the following requirements by convention:

- Its header should be as follows (you can use any identifier for the Object parameter): `public override bool Equals(Object o)`
- It should return false if the argument is null.
- It should return true if an object is compared to itself.
- It should return true only if both of the following are true: `oneObject.Equals(anotherObject)` `anotherObject.Equals(oneObject)`
- If oneObject.Equals(anotherObject) returns true and oneObject.Equals(aThirdObject) returns true, then anotherObject.Equals(aThirdObject) should also be true.

When you override the Equals() method, you should also override the GetHashCode() method, because Equals() uses GetHashCode() and two objects that are considered equal should have the same hash code. A hash code is a number that should uniquely identify an object; you might use hash codes in some advanced C# applications. For example,

Figure 8-21 shows an application that declares two Employees from a class in which the GetHashCode() method has not been overridden. The output in Figure 8-22 shows a unique number for each object. (The number, however, is meaningless to you.) If you choose to override the GetHashCode() method, you should write this method so it returns a unique integer for every object—an Employee number, for example.

In cooking, hash is a dish that is created by mixing ingredients. The term hash code derives from the fact that the code is created by mixing some of an object's data.

A hash code is sometimes called a “fingerprint” for an object because it uniquely identifies the object. In C#, the default implementation of the GetHashCode() method does not guarantee unique return values for different objects. However, if GetHashCode() is explicitly implemented in a derived class, it must return a unique hash code.

```
using System;
public class TestHashCode
{
    public static void Main()
    {
        Employee first = new Employee();
        Employee second = new Employee();
        Console.WriteLine(first.GetHashCode());
        Console.WriteLine(second.GetHashCode());
    }
}
```

Figure 8-21 TestHashCode program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_360_0.png)

Figure 8-22 Output of the TestHashCode program

You first used the Equals() method to compare String objects in Chapter 2. When you use Equals() with Strings, you use the String class’s Equals() method that compares String contents as opposed to String addresses. In other words, the Object class’s Equals() method has already been overridden in the String class.

In Chapter 7, you learned to overload operators. If you overload == or != for a class, you will receive warning messages if you do not also override both the Equals() and GetHashCode() methods.

> NOTE Although you can write an Equals() method for a class without overriding GetHashCode(), you receive a warning message. See the C# documentation for information on the Hashtable class.

When you create an Equals() method to override the one in the Object class, the parameter must be an Object. For example, if you consider Employee objects equal when the EmpNum properties are equal, then an Employee class Equals() method might be created as follows:

```
public override bool Equals(Object e)
{
    bool equal;
    Employee temp = (Employee)e;
    if (EmpNum == temp.EmpNum)
        equal = true;
    else
        equal = false;
    return equal;
}
```

In the shaded second statement in the method, the Object argument is cast to an Employee so the Employee's EmpNum can be compared. If you did not perform the cast, and tried to make the comparison with o.EmpNum, the method would not compile because an Object does not have an EmpNum.

An even better alternative is to ensure that compared objects are the same type before making any other decisions. For example, the Equals() method in Figure 8-23 uses the GetType() method with both the this object and the parameter before proceeding. If the compared objects are not the same type, then the Equals() method should return false.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_361_0.png)

### TWO TRUTHS AND A LIE: USING THE Object CLASS

- 1. The Object class contains a method named GetType() that returns an object's type, or class.
- 2. If you do not override the ToString() method for a class, it returns the value of all the strings within the class.
- 3. The Object class's Equals() method returns true if two Objects have the same memory address—that is, if one object is a reference to the other and both are literally the same object.
The false statement is #2. If you do not override the ToString() method for a class, it returns a string that holds the name of the class.

## WORKING WITH BASE CLASS CONSTRUCTORS

When you create any object, you are calling a class constructor method that has the same name as the class itself; for example:

```
SomeClass anObject = new SomeClass();
```

When you instantiate an object that is a member of a derived class, you call both the constructor for the base class and the constructor for the extended, derived class. When you create any derived class object, the base class constructor must execute first; only then does the derived class constructor execute.

> **NOTE** When you create any object, you call its constructor and the Object constructor because all classes are derived from Object. So, when you create a base class and a derived class, and instantiate a derived class object, you call three constructors: one from the Object class, one from the base class, and one from the derived class.

In the examples of inheritance you have seen so far in this chapter, each class contained default constructors, so their execution was transparent. However, you should realize that when you create a subclass, both the base and derived constructors execute. For example, consider the abstracted Employee and CommissionEmployee classes in Figure 8-24. Employee contains just two fields and a constructor; CommissionEmployee descends from Employee and contains a constructor as well. The DemoSalesperson4 program in Figure 8-25 contains just one statement; it instantiates a CommissionEmployee. The output in Figure 8-26 shows that this one statement causes both constructors to execute.

Of course, most constructors perform many more tasks than printing a message to inform you that they exist. When constructors initialize variables, you usually want the base class constructor to initialize the data fields that originate in the base class. The derived class constructor needs to initialize only the data fields that are specific to the derived class.
