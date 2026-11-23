```
mLastName = value
End Set
End Property
```

Code snippet from Person

At this point, the Errors window in the IDE will display a list of locations where you need to alter your code to compensate for the change. This is a graphic illustration of a base-class change that causes cascading changes throughout your application. In this case, you have changed the base-class interface, thus changing the interface of all subclasses in the inheritance chain.

To avoid having to fix code throughout your application, always strive to keep as much consistency in your base class interface as possible. In this case, you can implement a read-only `Name` property that returns the full name of the Contact:

```
Public ReadOnly Property Name() As String
    Get
        Return mFirstName & " " & mLastName
    End Get
End Property
```

Code snippet from Person

This resolves most of the items in the Errors window. You can fix any remaining issues by using the FirstName and LastName properties. For example, in Form1 you can change the code behind your button to the following:

```
Private Sub Button1_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles Button1.Click
    Dim obj As New Customer
    obj.FirstName = "Amanda"
    obj.LastName = "Adams"
    CType(obj, Interfaces.IPrintableObject).Print()
End Sub
```

Code snippet from Form1

Any change to a base class interface is likely to cause problems, so think carefully before making such a change.

# Implementation Changes

Unfortunately, there is another, more subtle type of change that can wreak more havoc on your application: an implementation change. This is the core of the fragile-base-class problem.

Encapsulation provides you with a separation of interface from implementation. However, keeping your interface consistent is merely a syntactic concept. If you change the implementation, you are making a semantic change, a change that does not alter any of your syntax but can have serious ramifications on the real behavior of the application.

In theory, you can change the implementation of a class, and as long as you do not change its interface, any client applications using objects based on that class will continue to operate without change. Of course, reality is never as nice as theory, and more often than not a change to the implementation will have some consequences on the behavior of a client application.

For example, you might use a SortedList to sort and display some Customer objects. To do this, add a new button to Form1 with the following code:

```
Private Sub btnSort_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles btnSort.Click
    Dim col As New Generic.SortedDictionary(Of String, Customer)
    Dim obj As Customer
```