
The code still interacts with the original Name property as implemented in the Person class, but you are now also invoking the overloaded version of the property implemented in the Employee class.

![](img/855329d412afe94041d9d66af91073f1_188_0.png)

FIGURE 3-7

## Overriding Methods

So far, you have seen how to implement a base class and then use it to create a subclass. You also extended the interface by adding methods, and you explored how to use overloading to add methods that have the same name as methods in the base class but with different parameters.

However, sometimes you may want to not only extend the original functionality, but also actually change or entirely replace the functionality of the base class. Instead of leaving the existing functionality and just adding new methods or overloaded versions of those methods, you might want to entirely override the existing functionality with your own.

You can do exactly that. If your base class allows it, then you can substitute your own implementation of a base class method — meaning your new implementation will be used instead of the original.

## The Overridable Keyword

By default, you can't override the behavior of methods on a base class. The base class must be coded specifically to allow this to occur, by using the Overridable keyword. This is important, as you may not always want to allow a subclass to entirely change the behavior of the methods in your base class. However, if you do wish to allow the author of a subclass to replace your implementation, you can do so by adding the Overridable keyword to your method declaration.

Returning to the employee example, you may not like the implementation of the BirthDate method as it stands in the Person class. Suppose, for instance, that you can't employ anyone younger than 16 years of age, so any birth-date value more recent than 16 years ago is invalid for an employee.

To implement this business rule, you need to change the way the BirthDate property is implemented. While you could make this change directly in the Person class, that would not be ideal. It is perfectly acceptable to have a person under age 16, just not an employee.

Open the code window for the Person class and change the BirthDate property to include the Overridable keyword

```vbnet
Public Overridable Property BirthDate() As Date
    Get
        Return mBirthDate
    End Get
    Set(ByVal value As Date)
        mBirthDate = value
    End Set
End Property
```

Code snippet from Person

This change allows any class that inherits from Person to entirely replace the implementation of the BirthDate property with a new implementation.

By adding the Overridable keyword to your method declaration, you are indicating that you allow any subclass to override the behavior provided by this method. This means you are permitting a subclass to totally ignore your prior implementation, or to extend your implementation by doing other work before or after your implementation is run.

If the subclass does not override this method, the method works just like a regular method and is automatically included as part of the subclass's interface. Putting the Overridable keyword on a method simply allows a subclass to override the method if you choose to let it do so.

## The Overrides Keyword

In a subclass, you override a method by implementing a method with the same name and parameter list as the base class, and then you use the Overrides keyword to indicate that you are overriding that method.

This is different from overloading, because when you overload a method you are adding a new method with the same name but a different parameter list. When you override a method, you are actually replacing the original method with a new implementation.

Without the Overrides keyword, you will receive a compilation error when you implement a method with the same name as one from the base class. Open the code window for the Employee class and add a new BirthDate property:

```vbnet
Public Class Employee
    Inherits Person

    Public Property HireDate As Date
    Public Property Salary As Double
    Public Property BirthDate As Date

    Private mNames As New Generic.Dictionary(Of NameTypes, String)

    Public Overrides Property BirthDate() As Date
        Get
            Return mBirthDate
        End Get
        Set(ByVal value As Date)
            If DateDiff(DateInterval.Year, Value, Now) >= 16 Then
                mBirthDate = value
            Else
                Throw New ArgumentException( _
                    "An employee must be at least 16 years old.")
            End If
        End Set
    End Property
```

Because you are implementing your own version of the property, you have to declare a variable to store that value within the Employee class. This is not ideal, and there are a couple of ways around it, including the ByVal base keyword and the Protected scope.

Notice also that you have enhanced the functionality in the Set block, so it now raises an error if the new birth-date value would cause the employee to be less than 16 years of age. With this code, you have now entirely replaced the original BirthDate implementation with a new one that enforces your business rule (see Figure 3-8).

The diagram now includes a BirthDate method in the Employee class. While perhaps not entirely intuitive, this is how the class diagram indicates that you have overridden the method. If you hover the mouse over the BirthDate property in the Employee class, the tooltip will show the method signature, including the Overrides keyword.

If you run your application and click the button on the form, then everything should work as it did before, because the birth date you are supplying conforms to your new business rule. Now change the code in your form to use an invalid birth date:

```vbnet
With emp
    .Name = "Fred"
    .Name(NameTypes.Formal) = "Mr. Frederick R. Jones, Sr."
    .Name(NameTypes.Informal) = "Freddy"
    .BirthDate = #1/1/2000#
End With
```

When you run the application (from within Visual Studio) and click the button, you receive an error indicating that the birth date is invalid. This proves that you are now using the implementation of the BirthDate method from the Employee class, rather than the one from the Person class. Change the date value in the form back to a valid value so that your application runs properly.

## The MyBase Keyword

You have just seen how you can entirely replace the functionality of a method in the base class by overriding it in your subclass. However, this can be somewhat extreme; sometimes it's preferable to override methods so that you extend the base functionality, rather than replace it.

To do this, you need to override the method using the Overrides keyword as you just did, but within your new implementation you can still invoke the original implementation of the method. This enables you to add your own code before or after the original implementation is invoked — meaning that you extend the behavior while still leveraging the code in the base class.

To invoke methods directly from the base class, you can use the MyBase keyword. This keyword is available within any class, and it exposes all the methods of the base class for your use.

> Even a base class such as Person is an implicit subclass of System.Object, so it can use MyBase to interact with its base class as well.

This means that within the BirthDate implementation in Employee, you can invoke the BirthDate implementation in the base class Person. This is ideal, as it means that you can leverage any existing functionality provided by Person while still enforcing your Employee-specific business rules.

To take advantage of this, you can enhance the code in the Employee implementation of BirthDate. First, remove the declaration of mBirthDate from the Employee class. You won't need this variable any longer because the Person implementation will keep track of the value on your behalf. Then, change the BirthDate implementation in the Employee class as follows:

```vbnet
Public Overrides Property BirthDate() As Date
    Get
        Return MyBase.BirthDate
    End Get

    Set (ByVal value As Date)
        If DateDiff(DateInterval.Year, Value, Now) >= 16 Then
            MyBase.BirthDate = value
        Else
            Throw New ArgumentException( _
                "An employee must be at least 16 years old.")
        End If
    End Set
End Property
```

Run your application and you will see that it works just fine and returns the error, even though the Employee class no longer contains any code to actually keep track of the birth-date value. You have effectively merged
