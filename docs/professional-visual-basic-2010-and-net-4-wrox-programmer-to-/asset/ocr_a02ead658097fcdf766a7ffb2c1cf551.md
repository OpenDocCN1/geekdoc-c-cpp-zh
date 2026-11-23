```
.BirthDate = #1/1/1960#
    txtName.Text = Name
    txtBirthDate.Text = Format(.BirthDate, "Short date")
    txtAge.Text = CStr(.Age)
End With
End Sub
```

Now you are declaring the variable to be of type Person, but you are creating an object that is of data type Employee. You did this earlier in the chapter when exploring the Overrides keyword as well, and in that case you discovered that the version of the method that was invoked was based on the data type of the object. The BirthDate implementation in the Employee class was invoked.

If you run the application now, you will see that the rules are different when the Shadows keyword is used. In this case, the implementation in the Person class is invoked, giving you the buggy negative value. When the implementation in the Employee class is ignored, you get the exact opposite behavior of what you get with Overrides.

The following table summarizes which method implementation is invoked based on the variable and object data types when using shadowing:

| VARIABLE TYPE | OBJECT TYPE | METHOD INVOKED |
|---|---|---|
| Base | Base | Base |
| Base | Subclass | Base |
| Subclass | Base | Subclass |
| Subclass | Subclass | Subclass |

In most cases, the behavior you will want for your methods is accomplished by the Overrides keyword and virtual methods. However, in cases where the base-class designer does not allow you to override a method and you want to do it anyway, the Shadows keyword provides you with the needed functionality.

# Shadowing Arbitrary Elements

The Shadows keyword can be used not only to override nonvirtual methods, but also to totally replace and change the nature of a base-class interface element. When you override a method, you are providing a replacement implementation of that method with the same name and method signature. Using the Shadows keyword, you can do more extreme things, such as change a method into an instance variable or change a property into a function.

However, this can be very dangerous, as any code written to use your objects will naturally assume that you implement all the same interface elements and behaviors as your base class, because that is the nature of inheritance. Any documentation or knowledge of the original interface is effectively invalidated because the original implementation is arbitrarily replaced.

![](bbox=[0.15, 0.68, 0.85, 0.75])

To see how you can replace an interface element from the base class, let's entirely change the nature of the Age property. In fact, let's change it from a read-only property to a read-write property. You could get even more extreme — change it to a Function or a Sub.

Remove the Age property from the Employee class and add the following code:

```
Public Shadows Property Age() As Integer
    Get
        Return CInt(DateDiff(DateInterval.Year, BirthDate, Now))
    End Get
    Set(ByVal value As Integer)
End Property
```