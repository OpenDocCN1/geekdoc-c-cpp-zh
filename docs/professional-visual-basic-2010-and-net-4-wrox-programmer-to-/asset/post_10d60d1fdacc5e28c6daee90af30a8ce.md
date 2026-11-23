
```vb
Set(ByVal value As String)
    mName = value
End Set
End Property
```

Code snippet from Person

With that done, the Name method can now be overridden by any derived class. In the Employee class, you can now override the Name method, replacing the functionality provided by the Person class. First, add a Normal option to the Enum that controls the types of Name value you can store:

```vb
Public Enum NameTypes
    Informal = 1
    Formal = 2
    Normal = 3
End Enum
```

Now you can add code to the Employee class to implement a new Name property. This is in addition to the existing Name property already implemented in the Employee class:

```vb
Public Overloads Overrides Property Name() As String
    Get
        Return mNames(NameTypes.Normal)
    End Get
    Set(ByVal value As String)
        mNames(NameTypes.Normal) = value
    End Set
End Property
```

Code snippet from Person

Note that you are using both the Overrides keyword (to indicate that you are overriding the Name method from the base class) and the overloads keyword (to indicate that you are overloading this method in the subclass).

This new Name property merely delegates the call to the existing version of the Name property that handles the parameter-based names. To complete the linkage between this implementation of the Name property and the parameter-based version, you need to make one more change to that original overloaded version:

```vb
Public Overloads Property Name(ByVal type As NameTypes) As String
    Get
        Return mNames(Type)
    End Get
    Set(ByVal value As String)
        If mNames.ContainsKey(type) Then
            mNames.Item(type) = value
        Else
            mNames.Add(type, value)
        End If
        If type = NameTypes.Normal Then
            MyBase.Name = value
        End If
    End Set
End Property
```

Code snippet from Person

This way, if the client code sets the Name property by providing the Normal index, you are still updating the name in the base class as well as in the Dictionary object maintained by the Employee class.

## Shadowing

Overloading enables you to add new versions of existing methods as long as their parameter lists are different. Overriding enables your subclass to entirely replace the implementation of a base-class method with a new method that has the same method signature. As you just saw, you can even combine these concepts not only to replace the implementation of a method from the base class, but also to simultaneously overload that method with other implementations that have different method signatures.

However, anytime you override a method using the Overrides keyword, you are subject to the rules governing virtual methods — meaning that the base class must give you permission to override the method. If the base class does not use the Overridable keyword, then you can’t override the method. Sometimes, however, you may need to override a method that is not marked as Overridable, and shadowing enables you to do just that.

The Shadows keyword can also be used to entirely change the nature of a method or other interface element from the base class, although that is something which should be done with great care, as it can seriously reduce the maintainability of your code. Normally, when you create an Employee object, you expect that it can act not only as an Employee, but also as a Person because Employee is a subclass of person. However, with the Shadows keyword, you can radically alter the behavior of an Employee class so that it does not act like a Person. This sort of radical deviation from what is normally expected invites bugs and makes code hard to understand and maintain.

Shadowing methods is very dangerous and should be used as a last resort. It is primarily useful in cases for which you have a preexisting component, such as a Windows Forms control that was not designed for inheritance. If you absolutely must inherit from such a component, you may need to use shadowing to “override” methods or properties. Despite the serious limits and dangers, it may be your only option. You will explore this in more detail later. First, let’s see how Shadows can be used to override nonvirtual methods.

## Overriding Nonvirtual Methods

Earlier in the chapter, you learned about virtual methods and how they are automatically created in Visual Basic when the Overrides keyword is employed. You can also implement nonvirtual methods in Visual Basic. Nonvirtual methods are methods that cannot be overridden and replaced by subclasses, so most methods you implement are nonvirtual.

> If you do not use the Overridable keyword when declaring a method, then it is nonvirtual.

In the typical case, nonvirtual methods are easy to understand. They can’t be overridden and replaced, so you know that there’s only one method by that name, with that method signature. Therefore, when you invoke it, there is no ambiguity about which specific implementation will be called. The reverse is true with virtual methods, where there may be more than one method of the same name, and with the same method signature, so you should understand the rules governing which implementation will be invoked.

Of course, you knew it couldn’t be that simple, and it turns out that you can override nonvirtual methods by using the Shadows keyword. In fact, you can use the Shadows keyword to override methods regardless of whether or not they have the Overridable keyword in the declaration.

> The Shadows keyword enables you to replace methods on the base class that the base-class designer didn't intend to be replaced.

Obviously, this can be very dangerous. The designer of a base class must be careful when marking a method as Overridable, ensuring that the base class continues to operate properly even when that method is replaced by another code in a subclass. Designers of base classes typically just assume that if they do not mark a method as Overridable, it will be called and not overridden. Thus, overriding a nonvirtual method by using the Shadows keyword can have unexpected and potentially dangerous side effects, as you are doing something that the base-class designer assumed would never happen.

If that isn’t enough complexity, it turns out that shadowed methods follow different rules than virtual methods when they are invoked. That is, they do not act like regular overridden methods; instead, they follow a different set of rules to determine which specific implementation of the method will be invoked. In particular, when you call a nonvirtual method, the data type of the variable refers to the object that indicates which implementation of the method is called, not the data type of the object, as with virtual methods.

To override a nonvirtual method, you can use the Shadows keyword instead of the Overrides keyword. To see how this works, add a new property to the base Person class:

```vb
Public ReadOnly Property Age() As Integer
    Get
        Return CInt(DateDiff(DateInterval.Year, Now, BirthDate))
    End Get
End Property
```

Here you have added a new method called Age to the base class, and thus automatically to the subclass. This code has a bug, introduced intentionally for illustration. The DateDiff parameters are in the wrong order, so you will get negative age values from this routine. The bug was introduced to highlight the fact that sometimes you will find bugs in base classes that you didn’t write (and which you can’t fix because you don’t have the source code).

The following example walks you through the use of the Shadows keyword to address a bug in your base class, acting under the assumption that for some reason you can’t actually fix the code in the Person class.

Note that you are not using the Overridable keyword on this method, so any subclass is prevented from overriding the method by using the Overrides keyword. The obvious intent and expectation of this code is that all subclasses will use this implementation and not override it with their own.

However, the base class cannot prevent a subclass from shadowing a method, so it does not matter whether you use Overridable or not; either way works fine for shadowing.

Before you shadow the method, let’s see how it works as a regular nonvirtual method. First, you need to change your form to use this new value. Add a text box named txtAge and a related label to the form. Next, change the code behind the button to use the Age property. You will include the code to display the data on the form right here to keep things simple and clear:

```vb
Private Sub btnOK_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnOK.Click

    Dim person As Employee = New Employee()

    With person
        .Name = "Fred"
        .BirthDate = #1/1/1960#

        txtName.Text = .Name
        txtBirthDate.Text = Format(.BirthDate, "Short date")
        txtAge.Text = CStr(.Age)
    End With

End Sub
```

Remember to change the Employee birth-date value to something valid. At this point, you can run the application. The age field should appear in your display as expected, though with a negative value due to the bug we introduced. There’s no magic or complexity here. This is basic programming with objects, and basic use of inheritance as described earlier in this chapter.

Of course, you don’t want a bug in your code, but nor do you have access to the Person class, and the Person class doesn’t allow you to override the Age method, so what can you do? The answer lies in the Shadows keyword, which allows you to override the method anyway.
