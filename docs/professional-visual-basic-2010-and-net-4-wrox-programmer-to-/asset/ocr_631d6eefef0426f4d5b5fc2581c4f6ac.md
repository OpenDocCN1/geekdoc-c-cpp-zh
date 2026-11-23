There is a substantial performance penalty for using late binding. The existence of each method is discovered dynamically at runtime, and that discovery takes time. Moreover, the mechanism used to invoke a method through late binding is not nearly as efficient as the mechanism used to call a method that is known at compile time.

To make this more obvious, change the code in Form1 by adding a generic routine that displays the distance:

```
```vb
Private Sub btnEncapsulation_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnEncapsulation.Click

    Dim obj As New Encapsulation
    ShowDistance(obj)

End Sub

Private Sub ShowDistance(ByVal obj As Object)
    MsgBox(obj.DistanceTo(10, 10))
End Sub
```
```

Notice that the new ShowDistance routine accepts a parameter using the generic Object data type — so you can pass it literally any value — String, Integer, or one of your own custom objects. It will throw an exception at runtime, however, unless the object you pass into the routine has a DistanceTo method that matches the required method signature.

You know that your Encapsulation object has a method matching that signature, so your code works fine. Now let’s add another simple class to demonstrate polymorphism. Add a new class to the project by selecting Project ▸ Add Class and name it Poly.vb:

```
```vb
Public Class Poly
    Public Function DistanceTo(ByVal x As Single, ByVal y As Single) As Single
        Return x * y
    End Function
End Class
```
```

This class is about as simple as you can get. It exposes a DistanceTo method as part of its interface and provides a very basic implementation of that interface.

You can use this new class in place of the Encapsulation class without changing the ShowDistance method by using polymorphism. Return to the code in Form1 and make the following change:

```
```vb
Private Sub btnEncapsulation_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnEncapsulation.Click

    Dim obj As New Poly
    ShowDistance(obj)

End Sub
```
```

Even though you changed the class of object you are passing to ShowDistance to one with a different overall interface and different implementation, the method called within ShowDistance remains consistent, so your code will run.

# Polymorphism with Multiple Interfaces

Late binding is flexible and easy, but it is not ideal because it defeats the IDE and compiler type checking that enables you to fix bugs due to typos during the development process. It also has a negative impact on performance.