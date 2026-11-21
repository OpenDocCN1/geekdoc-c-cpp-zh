
additional constructors added to the Employee class. One initializes an Employee object based on the calling code passing in an id parameter; the other uses the employee's email address to initialize the object.

### C#

```
public Employee(int id)
{
    //init default values for the employee defined by
    the given ID
}
public Employee(string emailAddress)
{
    //init default values for the employee defined by
    the given email
}
```

### VB

```
Public Sub Employee(ByVal id As Integer)
    'init default values for the employee defined by the
    given ID
End Sub
Public Sub Employee(ByVal emailAddress As String)
    'init default values for the employee defined by the
    given email
End Sub
```

## Static (Shared in VB) Members and Objects

Sometimes you do not want the full behavior of a class for all your methods. Instead, you might want to define certain methods that are not part of an instance of the class. These methods often retrieve information or calculate values but are not part of a specific object. In these cases, you can create entire classes or just specific methods of a class as static (or shared in Visual Basic).

The Shared and static keywords, when applied to a method, indicate that the method can be called without creating an instance of the class that contains it. Shared and static can also be defined at the class level. In this case, you are indicating that the class only contains shared and static methods, and you cannot create an instance of it. For example, you might add a static helper method to the Employee class to check to see whether an employee is active in the system before you create an instance. This declaration would look like this.

### C#

```
public static bool IsActive(string emailAddress)
{
    //check to see if an employee has been added to the
    system
}
```

### VB

Click here to view code image

```
Public Shared Function IsActive(ByVal emailAddress As
String) As Boolean
	'check to see if an employee has been added to the
	system
End Function
```

## Enumerations

Enumerations enable you to create a group of named values that help improve
your code readability. Each item in an enumeration is a unique numerical value
(byte, sbyte, short, ushort, int, uint, long, or ulong). Note that
the default is int. You can pass around the enumeration value as a name rather
than an actual value. In this way, your code doesn’t rely on arbitrary, “magic”
numbers. Instead, the code is sensible and readable.

You create an enumeration using the enum keyword. For example, you might
add an enumeration to the Employee class to store the employment status of
an employee. This would enable you to make decisions in your code based on
the specific status of an employee. To define this enumeration, you add code as
follows to the Employee class.

### C#

```
enum EmploymentStatus
{
	Salaried,
	Hourly,
	Contract,
	Other
}
```

### VB

```
Enum EmploymentStatus
	Salaried
	Hourly
	Contract
	Other
End Enum
```

## Inheritance

You can define a new class based on an existing class, which is called
inheritance. You use inheritance to extend (or add to) the functionality of a base
class. Classes that extend a base class are said to derive their functionality
from another class. That is, they contain all the functionality of the base class
plus any additional functionality added to the new class.

You indicate inheritance in Visual Basic using the Inherits keyword; in
C# you add a colon and the base class name following the name of the new
class. For example, suppose you implement a Manager class that derives
from Employee. The Manager class contains all the members of an
Employee but might add special properties and methods specific to a
Manager. You define this new class as follows.

### C#

```
class Manager: Employee
{
}
```

### VB

```
Public Class Manager
Inherits Employee

End Class
```

Note that you can actually define a base class that cannot be created. Instead, it only exists to form the basis for a new class. Other classes can derive from it, but you cannot create a direct instance of just the base class. This is done by adding the MustInherit (VB) or abstract (C#) keyword in front of the class definition. The keyword NotInheritable (VB) or sealed (C#) indicates that the class cannot be used as the basis for a new class.

### Note

> .NET programmers can only derive from a single class. They cannot inherit from multiple base classes. However, they can implement multiple interfaces (as discussed next).

## Overriding Behavior

When you design your classes, consider how other developers might extend them. Your classes might serve as the base class for future derived classes. If this is the case, you might also consider which (if any) features of your base class you want to allow a derived class to override. The derived class may then implement a new version of one of your base methods, for example. This process is often referred to as polymorphism in OO programming.

To change the data or behavior of a base class, you can either add to the base class or override an existing member of the base class. Doing the latter gives you alternate behavior for the same function in your new class. You decide which members of your base class are available for override. You do so by marking them as virtual (Overridable in VB) members; this indicates that a derived class may override your base class functionality.

For example, suppose that you want to enable the CalculateYearlyCost method of the Employee class to be overridden when the Employee is used as the base for the Manager class. In this case, the calculation for a Manager is different for that of an Employee. You therefore mark the method inside the Employee class as virtual (C#) or Overridable (VB), as follows.

### C#

Click here to view code image

```
public class Employee
{
public virtual float CalculateYearlyCost()
{
}
}
```

### VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_130_0.png)

```
Public Class Employee
    Public Overridable Function CalculateYearlyCost() As
        Single
    End Function
End Class
```

You can then override this method in the derived class. You do so using the override (C#) or Overrides (VB) keyword. You can still call the method on the base class if you need to by using the base (C#) or MyBase (VB) keyword. The following shows an example.

### C#

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_130_1.png)

```
class Manager : Employee
{
    public override float CalculateYearlyCost()
    {
        //add new functionality, access underlying method
        using base keyword
    }
}
```

### VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_130_2.png)

```
Public Class Manager
    Inherits Employee

    Public Overrides Function CalculateYearlyCost() As
        Single
        'add new functionality, access underlying method
        using MyBase
    End Function
End Class
```

## Hiding Members

There is a second way you can override the functionality of a base class. It involves using the keyword new (C#) or Shadows (VB) to redefine the base method. Overriding in this manner hides the base class members. However, the base class member is still called if an instance of the derived class gets downcast to an instance of the base class. This type of overriding is referred to as hiding by name. For example, you could replace the C# keyword override with new or the VB Overrides with Shadows to implement this type of behavior.

You need to be careful about hiding members versus overriding because downcasting can occur often. For example, you might be working with a collection of `Employee` objects (some of type `Manager` and some of type `Employee`). If you iterate over the list using the base class (for each employee), you get a different method called on the `Manager` class depending on whether you hid the member (in which case, the base class method is called) or override the member (in which case, the derived class method is called).

## Overloading Members

You can also create multiple versions of the same procedure. All versions of a procedure can be defined inside the same class, or you can have a few versions in a base class and yet other versions in a derived class. This is useful when you need to preserve the name of the procedure but need to create different versions that each take different parameters. Creating multiple versions of a procedure is called overloading or hiding by signature (as in the method's calling signature).

Overloading a method must follow rules designed to make each overload somehow different from all the others. Of course, each overload has the same name. However, you must change either the number of parameters the method accepts, the data type of one or more of those parameters, or the order of the parameters. You create a valid overload by changing one or more of these items to make the overload signature unique. Note that changing the return type, if the method returns a value, is not sufficient to create an overload; nor is changing just a parameter modifier.

For example, suppose you were creating a method to return the number of vacation days left for an employee. You might allow the users of this method to get the vacation days left for the current year, a supplied month, or a supplied month and year. In this case, the users of your method see a single method with multiple overloads. You implement this overloading similar to the following code.

### C#

Click here to view code image

```
public short GetVacationUsed()
{
    //returns all vacation used in the current year
}

public short GetVacationUsed(short monthNumber)
{
    //returns all vacation used in the given month of
the current year
}

public short GetVacationUsed(short monthNumber, short
year)
{
    //returns all vacation used in the given month and
year
}
```

### VB
