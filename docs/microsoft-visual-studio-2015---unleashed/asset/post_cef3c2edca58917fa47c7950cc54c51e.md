
functions together to create new functions, create recursive functions, and more. These powerful features in F# allow you to more easily tackle complex algorithms with less code (and often less pain) than it would take with the standard object-oriented (OO)-only languages of Visual Basic and C#. Having F# inside of Visual Studio also means that you can leverage the .NET Framework, get the benefits of the Common Language Runtime (CLR) (including calling to and from other .NET code), and have debugging and other related tools support.

### Note

F# is both a new language and a new way of programming. You need to spend time to be able to “think” in F#. There is not room in this book to present the language. In addition, most .NET developers still write nearly all their code in Visual Basic or C#. Therefore, we focus on those two languages throughout this book.

## Programming Objects

Programming in .NET is an object-oriented experience. You write your own classes and leverage those created by Microsoft (forms, controls, and libraries). In fact, every .NET application has at least one class, and more often it has hundreds. You can extend classes with new functionality (inheritance), define classes based on a contract (interface), and override the behavior of existing classes (polymorphism). This section looks at defining objects .NET code.

### Classes

Think of classes as the container for your code. Classes define how you hold data (properties) and perform actions (methods); they communicate how your class works after it’s created (instantiated). When you create an instance of the class, it is an object and can actually maintain its own state and execute code to update and give access to it.

You define a class using the Class keyword. The following shows an example.

```
C#
public class Employee
{
}
```

```
VB
Public Class Employee
End Class
```

### Fields and Properties

You add code to a class to define its data and behavior. Data for your class can be stored in fields or properties. Fields and properties are similar; both define data that is contained in the class. The difference is that properties can provide a means to protect the access (setting and getting) to field data. Fields are typically private variables defined by the class, accessible only from the class code, and defined as follows.

```
C#

public class Employee
{
    private string _name;
}
```

```
VB

Public Class Employee
    Private _name As String
End Class
```

You can define public fields on your class to make them accessible from any other class code. However, it is a best practice to encapsulate public data inside a property. This way you can control whether to expose the ability to read or write the value of a property. Properties are typically backed by an internal, private field. This is called data hiding and is implemented with the Private keyword. For example, the previously defined field can be encapsulated into a property as follows.

```
C#

public class Employee
{
    private string _name;

    public string Name
    {
        get { return _name; }
        set { _name = value; }
    }
}
```

Click here to view code image

```
VB

Public Class Employee
    Private _name As String

    Public Property Name() As String
        Get
            Return _name
        End Get
        Set(ByVal value As String)
            _name = value
        End Set
    End Property
End Class
```

You can also create read-only properties. This is useful when you want to reserve the writing of the property's value to code running inside the class. You create a read-only property by not implementing the set statement in the property definition. In Visual Basic, you also have to add the ReadOnly keyword. For example, suppose you want to add an Id property to the Employee class defined previously. This Id can be read by anyone, but its value (backed by _Id) is only set by internal class code. You could implement a read-only property as follows.

C#

```
private int _id;

public int Id
{
    get { return _id; }
}
```

VB

Click here to view code image

```
Private _id As Integer
Public ReadOnly Property Id() As Integer
    Get
        Return _id
    End Get
End Property
```

### Methods

Methods represent the blocks of code in your class that, when called, perform some specific action. This action could be reading or writing from a database, calling other methods, calculating a value, processing some business rules and returning a result, or whatever you need your code to do.

Methods are defined by their names and access levels; see the next section for more details on access levels. In Visual Basic, you also need to add the Sub keyword to define a method that does not return a value. In C#, this is done by indicating the return type of void before the method name. For example, if you were to add a Save method to the Employee class previously defined, the code would look like this.

C#

Click here to view code image

```
public void Save()
{
    //implementation code goes here
}
```

VB

Click here to view code image

```
Public Sub Save()
    'implementation code goes here
End Sub
```

Methods often return values to the code that called the method. To define a method that returns a value, you must indicate the method's return type (the class type of the returned data). In Visual Basic, you also use the keyword Function (instead of Sub). You use the Return keyword to indicate the value to return from your code. For example, if you were to add a method to calculate an employee's remaining sick day, you would do so as follows.

C#

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_125_0.png)

```
public int GetRemainingSickDays()
{
   int _sickDays = 0;
   //calculate remaining sick days
   return _sickDays;
}
```

VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_125_1.png)

```
Function GetRemainingSickDays() As Integer
   Dim _sickDays As Integer = 0
   'code to calculate remaining sick days
   Return _sickDays
End Function
```

In this example, note the return type defined in the method signature (first line of the method). Also note the use of the keyword Return to return a value from the method. In this case, that value is stored inside a variable defined as internal to the method.

### Member Accessibility

The properties, fields, and methods in your application are referred to as class members. Each member in your class is defined to have a specific access level. As you've seen, if you want other classes to be able to access a member, you must declare that member as public. If you want to reserve the member for accessibility only within the class, you declare it as private. These are two of the member accessibility levels available to you. The full complement of accessibility levels is described in Table 3.1.

| Level | Description |
| :--- | :--- |
| Public | Indicates that a member is publicly available to any code outside of the class. |
| Private | Indicates that the member is hidden and private to the class that contains the member. No code outside the class can directly access members defined as private. |
| Protected | Protected is similar to private. It indicates that the member is not exposed publicly. Rather, it is private to the class. However, protected members are also made available to any class that derives from the class that contains the protected method. (See the "Inheritance" section for more details.) |
| Internal | Indicates that a member is available to all code within the assembly that contains it. This means other classes within a compiled .dll or .exe can access the member. However, other assemblies that reference a given .dll cannot access its internal members. |
| Protected Internal | Indicates that the member is accessible by all code within an assembly and any code that derives from a class that contains the given member. |

TABLE 3.1 Member Accessibility Level in .NET

In addition to class-member accessibility, classes themselves use the same accessibility levels. You can declare a class as public, private, protected, and so on to define your intended usage. You want to make many classes private or protected to the class and deriving types. The classes you make public define the functionality you want to expose to other code.

### Constructors

A constructor is code that is called when a new instance of your class is created. This code is used to define how you want your class instance initialized, typically by setting default values or some related setup code. You create a constructor as you would a method. The difference is that you give the constructor the same name as the class; you also do not need to prefix the method with void in C#. In Visual Basic, you can use the Sub New statement to create a default constructor for the class. This can be useful if you are initializing read-only properties. The following code shows an example for the Employee class.

C#

Click here to view code image

```
```csharp
public Employee()
{
    //init default values of an empty employee object
}
```
```

VB

Click here to view code image

```
```vb
Public Sub New()
    'init default values of an empty employee object
End Sub
```
```

A class can have multiple constructors to change the way in which the object is initialized. In these cases, each constructor is defined with a different set of parameters. In C#, the version of the constructor that does not take parameters is referred to as the default constructor. In Visual Basic, the Sub New construct is used to define the default constructor. The following shows a couple
