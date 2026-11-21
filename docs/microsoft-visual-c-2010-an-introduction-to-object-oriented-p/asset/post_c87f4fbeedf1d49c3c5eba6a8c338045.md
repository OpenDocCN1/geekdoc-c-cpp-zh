
## Overloading Operators

- All C# operators can be overloaded for a class.
- You cannot overload an operator for a built-in data type.
- Some operators must be overloaded in pairs.

The false statement is #1. You cannot overload the following operators: = && || == != checked unchecked new typeof as is

## Declaring an Array of Objects

Just as you can declare arrays of integers or doubles, you can declare arrays that hold elements of any type, including objects. Remember that object names are references. For example, you can create an array of references to seven Employee objects as follows:

```
Employee[] empArray = new Employee[7];
```

This statement reserves enough computer memory for the references to seven Employee objects named empArray[0] through empArray[6]. It does not actually construct those Employee objects; all the references are initialized to null. To create objects for the array, you must call the Employee() constructor seven times.

If the Employee class contains a default constructor, you can use the following loop to call the constructor seven times:

```
for (int x = 0; x < empArray.Length; ++x)
empArray[x] = new Employee();
```

As x varies from 0 through 6, each of the seven empArray objects is constructed.

When you create an array from a value type, such as int or char, the array holds the actual values. When you create an array from a reference type, such as a class you create, then the array holds the memory addresses of the objects. In other words, the array "refers to" the objects instead of containing the objects.

If you want to use a nondefault constructor, you must provide appropriate arguments. For example, if the Employee class contains a constructor with an int parameter, you can write the following:

```
Employee[] empArray = { new Employee(123),
new Employee(234), new Employee(345)};
```

To use a method that belongs to an object that is part of an array, you insert the appropriate subscript notation after the array name and before the dot-method. For example, to set all seven Employee IdNumber properties to 999, you can write the following:

```
for (int x = 0; x < empArray.Length; ++x)
empArray[x].IdNumber = 999;
```

## Using the Sort() and BinarySearch() Methods with Arrays of Objects

In the chapter Using Arrays, you learned about using the System.Array class's built-in BinarySearch() and Sort() methods with simple data types such as int, double, and string. The Sort() method accepts an array parameter and arranges its elements in descending order. The BinarySearch() method accepts a sorted array and a value that it attempts to match in the array.

A complication arises when you consider searching or sorting arrays of objects you create. When you create and sort an array of simple data items, there is only one type of value to consider, and the order is based on the Unicode value of that item. The classes that support simple data items each contain a method named CompareTo(), which provides the details of how the basic data types compare to each other. In other words, they define comparisons such as “2 is more than 1” and “B is more than A.” The Sort() and BinarySearch() methods use the CompareTo() method for the current type of data being sorted. In other words, Sort() uses the Int32 version of CompareTo() when sorting integers and the Char version of CompareTo() when sorting characters.

When you create a class in which comparisons will be made between objects, you must tell the compiler which field to use when making those comparisons. For example, you logically might sort an organization’s Employee objects by ID number, salary, department number, last name, hire date, or any field contained in the class. To tell C# which field to use for placing Employee objects in order, you must create an interface.

An interface is a data type, like a class. It is a collection of abstract methods (and perhaps other members) that can be used by any class, as long as the class provides a definition to override the interface’s do-nothing, or abstract, method definitions. Unlike a class, an interface cannot contain instance fields, and you cannot create objects from them.

> You learned about the built-in data type class names in Chapter 2; they are summarized in Table 2-1.

> You have been using the String class (and its string alias) throughout this book. The class also contains a CompareTo() method that you first used in Chapter 2.

You first learned about polymorphism in Chapter 1.

A class that implements an interface must override the interface's methods. When a method **overrides** another, it takes precedence over the method, hiding the original version. In other words, the methods in an interface are empty, and any class that uses them must contain a new version that provides the details. Interfaces define named behaviors that classes must implement, so that all classes can use the same method names but use them appropriately for the class. In this way, interfaces provide for polymorphism—the ability of different objects to use the same method names but act appropriately based on the context.

When a method overrides another, it has the same signature as the method it overrides. When methods are overloaded, they have different signatures. You will learn more about overriding methods and abstract methods and classes in the next chapter.

C# supports many interfaces. You can identify an interface name by its initial letter I.

C# contains an **IComparable** interface, which contains the definition for the CompareTo() method that compares one object to another and returns an integer. Figure 9-35 shows the definition of IComparable. The CompareTo() method accepts a parameter **Object**, but does not contain any statements; you must provide an implementation for this method in classes you create if you want the objects to be comparable. In other words, you must determine the meanings of **greater than**, **less than**, and **equal to** for the class.

**Object** is a class—the most generic of all classes. Every Employee object you create is not only an Employee, but also an Object. (This concept is similar to “every banana is a fruit” or “every collie is a dog.”) By using the type Object as a parameter, the CompareTo() method can accept anything. You will learn more about the Object class in the next chapter.

```
interface IComparable
{
    int CompareTo(Object o);
}
```

Figure 9-35 The IComparable interface

When you create a class whose instances will likely be compared by clients:

- You must include a single colon and the interface name IComparable after the class name.
- You must write a method that contains the following header: int IComparable.CompareTo(Object o)

To work correctly in methods such as BinarySearch() and Sort(), the CompareTo() method you create for your class must return an integer value. Table 9-2 shows the return values that every version of CompareTo() should provide.

| Return Value | Meaning |
|---|---|
| Negative | This instance is less than the compared object. |
| Zero | This instance is equal to the compared object. |
| Positive | This instance is greater than the compared object. |

### Table 9-2 Return values of IComparable.CompareTo() method

When you create a class that contains an IComparable.CompareTo() method, the method is an instance method and receives a this reference to the object used to call it. A second object is passed to the method; within the method, you first must convert, or cast, the passed object to the same type as the calling object's class, and then compare the corresponding fields you want from the this object and the passed object. For example, Figure 9-36 shows an Employee class that contains a shaded CompareTo() method and compares Employee objects based on the contents of their IdNumber fields.

> You first learned about casting in Chapter 2.

```csharp
class Employee : IComparable
{
    public int IdNumber {get; set;}
    public double Salary {get; set;}

    int IComparable.CompareTo(Object o)
    {
        int returnVal;
        Employee temp = (Employee)o;
        if(this.IdNumber > temp.IdNumber)
            returnVal = 1;
        else
            if(this.IdNumber < temp.IdNumber)
                returnVal = -1;
            else
                returnVal = 0;
        return returnVal;
    }
}
```

### Figure 9-36 Employee class using IComparable interface

The Employee class in Figure 9-36 uses a colon and IComparable in its class header to indicate an interface. The shaded method is an instance method; that is, it "belongs" to an Employee object. When another Employee is passed in as Object o, it is cast as an Employee
