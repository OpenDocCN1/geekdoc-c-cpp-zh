
structure and organization to code. As discussed earlier, the actual code within each method is called an implementation, while the declaration of the method itself is what defines the interface.

Methods are simply routines that are coded within the class to implement the services you want to provide to the users of an object. Some methods return values or provide information to the calling code. These are called *interrogative methods*. Others, called *imperative methods*, just perform an action and return nothing to the calling code.

In Visual Basic, methods are implemented using Sub (for imperative methods) or Function (for interrogative methods) routines within the class module that defines the object. Sub routines may accept parameters, but they do not return any result value when they are complete. Function routines can also accept parameters, and they always generate a result value that can be used by the calling code.

A method declared with the Sub keyword is merely one that returns no value. Add the following code to the Person class:

```vb
Public Sub Walk()
    ' implementation code goes here
End Sub
```

The Walk method presumably contains some code that performs some useful work when called but has no result value to return when it is complete. To make use of this method, you might write code such as this:

```vb
Dim myPerson As New Person()
myPerson.Walk()
```

Once you've created an instance of the Person class, you can simply invoke the Walk method.

## Methods That Return Values

If you have a method that does generate some value that should be returned, you need to use the Function keyword:

```vb
Public Function Age() As Integer
    Return CInt(DateDiff(DateInterval.Year, mBirthDate, Now()))
End Function
```

Note that you must indicate the data type of the return value when you declare a function. This example returns the calculated age as a result of the method. You can return any value of the appropriate data type by using the Return keyword.

You can also return the value without using the Return keyword by setting the value of the function name itself:

```vb
Public Function Age() As Integer
    Age = CInt(DateDiff(DateInterval.Year, mBirthDate, Now()))
End Function
```

This is functionally equivalent to the previous code. Either way, you can use this method with code similar to the following:

```vb
Dim myPerson As New Person()
Dim age As Integer
age = myPerson.Age()
```

The Age method returns an Integer data value that you can use in the program as required; in this case, you're just storing it in a variable.

## Indicating Method Scope

Adding the appropriate keyword in front of the method declaration indicates the scope:

```vb
Public Sub Walk()
```

This indicates that `Walk` is a public method and thus is available to code outside the class and even outside the current project. Any application that references the assembly can use this method. Being public, this method becomes part of the object's interface.

Alternately, you might restrict access to the method somewhat:

```vb
Friend Sub Walk()
```

By declaring the method with the `Friend` keyword, you are indicating that it should be part of the object's interface only for code inside the project; any other applications or projects that make use of the assembly will not be able to call the `Walk` method.

The `Private` keyword indicates that a method is only available to the code within your particular class:

```vb
Private Function Age() As Integer
```

Private methods are very useful to help organize complex code within each class. Sometimes the methods contain very lengthy and complex code. In order to make this code more understandable, you may choose to break it up into several smaller routines, having the main method call these routines in the proper order. Moreover, you can use these routines from several places within the class, so by making them separate methods, you enable reuse of the code. These subroutines should never be called by code outside the object, so you make them `Private`.

## Method Parameters

You will often want to pass information into a method as you call it. This information is provided via parameters to the method. For instance, in the `Person` class, you may want the `Walk` method to track the distance the person walks over time. In such a case, the `Walk` method would need to know how far the person is to walk each time the method is called. The following code is the full version `Person` class:

```vb
Public Class Person
    Public mName As String
    Private mBirthdate As Date
    Private mBirthPlace As String
    Public Sub Walk(ByVal distance As Integer)
        mTotalDistance += distance
    End Sub
    Public Function Age() As Integer
        Return DateDiff(DateInterval.Year, mBirthdate, Now())
    End Function
End Class
```

Code snippet from Person

With this implementation, a `Person` object sums all of the distances walked over time. Each time the `Walk` method is called, the calling code must pass an `Integer` value, indicating the distance to be walked. The code to call this method would be similar to the following:

```vb
Dim myPerson As New Person()
myPerson.Walk(12)
```

The parameter is accepted using the `ByVal` keyword, which indicates that the parameter value is a copy of the original value, whereas the `ByRef` creates a reference to the object. This is the default way in which Visual Basic accepts all parameters. Typically, this is desirable because it means that you can work with the parameter inside the code, changing its value with no risk of accidentally changing the original value in the calling code.

If you do want to be able to change the value in the calling code, you can change the declaration to pass the parameter by reference using the `ByRef` qualifier:

```vb
Public Sub Walk(ByRef distance As Integer)
```

In this case, you get a reference (or pointer) back to the original value, rather than a copy. This means that any change you make to the distance parameter is reflected back in the calling code, very similar to the way object references work, as discussed earlier in this chapter.

## Properties

The .NET environment provides for a specialized type of method called a property. A property is a method specifically designed for setting and retrieving data values. For instance, you declared a variable in the Person class to contain a name, so the Person class may include code to allow that name to be set and retrieved. This can be done using regular methods:

```vb
Public Sub SetName(ByVal Name As String)
    m_Name = Name
End Sub

Public Function GetName() As String
    Return m_Name
End Function
```

> Code snippet from Person

Using methods like these, you write code to interact with the object:

```vb
Dim myPerson As New Person()

myPerson.SetName("Jones")
MessageBox.Show(myPerson.GetName())
```

While this is perfectly acceptable, it is not as nice as it could be with the use of a property. A Property style method consolidates the setting and retrieving of a value into a single structure, and makes the code within the class smoother overall. You can rewrite these two methods into a single property. Add the following code to the Person class:

```vb
Public Property Name() As String
    Get
        Return _Name
    End Get
    Set(ByVal Value As String)
        _Name = Value
    End Set
End Property
```

> Code snippet from Person

With the introduction of Visual Studio 2010, the code above can be represented in a much simpler manner:

```vb
Public Property Name() As String
```

This method of defining a property actually creates a field called _Name which is not defined in the code, but by compiler. For most properties where you are not calculating a value during the get or set, this is the easiest way to define it.

By using a property method instead, you can make the client code much more readable:

```vb
Dim myPerson As New Person()

myPerson.Name = "Jones"
MessageBox.Show(myPerson.Name)
```

The Property method is declared with both a scope and a data type:

```vb
Public Property Name() As String
```

In this example, you'd declared the property as Public in scope, but it can be declared using the same scope options as any other method — Public, Friend, Private, or Protected.

The return data type of this property is String. A property can return virtually any data type appropriate for the nature of the value. In this regard, a property is very similar to a method declared using the Function keyword.
