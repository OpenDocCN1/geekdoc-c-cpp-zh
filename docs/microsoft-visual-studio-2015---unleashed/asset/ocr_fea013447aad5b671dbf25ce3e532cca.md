additional constructors added to the Employee class. One initializes an Employee object based on the calling code passing in an id parameter; the other uses the employee's email address to initialize the object.

# C#

[Click here to view code image]()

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

# VB

[Click here to view code image]()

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

# Static (Shared in VB) Members and Objects

Sometimes you do not want the full behavior of a class for all your methods. Instead, you might want to define certain methods that are not part of an instance of the class. These methods often retrieve information or calculate values but are not part of a specific object. In these cases, you can create entire classes or just specific methods of a class as static (or shared in Visual Basic).

The Shared and static keywords, when applied to a method, indicate that the method can be called without creating an instance of the class that contains it. Shared and static can also be defined at the class level. In this case, you are indicating that the class only contains shared and static methods, and you cannot create an instance of it. For example, you might add a static helper method to the Employee class to check to see whether an employee is active in the system before you create an instance. This declaration would look like this.

# C#

[Click here to view code image]()

```
public static bool IsActive(string emailAddress)
{
    //check to see if an employee has been added to the
    system
}
```