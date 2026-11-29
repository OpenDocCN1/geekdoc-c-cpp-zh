It is not just an unnecessarily strict check of the compiler. The discussed assignment can even lead to hurting type safety. Look at the following code:

```
Module Module1

    Public strings As IList(Of String) = New List(Of String) From
        ("Zero", "One", "Two", "Three", "Four")
    Public objects As IList(Of Object) = strings

    Sub Main()
        objects(3) = 3
        Dim three As String = strings(3)
    End Sub
End Module
```

If the objects = strings assignment were allowed, in the objects(3) = 3 assignment, an Integer was about to be inserted into a list of Strings and subsequently extracted as a String. This would be a type-safety violation, so that is why the assignment is invalid, resulting in compilation error.

Note that the whole situation is about how you can substitute instances of types with instances of other types. It is natural for OOP developers to think that substitutions are allowed by linear inheritance, but there are also other cases where theoretically collateral (and other types of) substitutions can be done.

The following code mirrors such a situation:

```
Public strings As IList(Of String) = New List(Of String)
Public objects As IEnumerable(Of Object) = strings
```

Note that IEnumerable(Of T) has a single method with the signature of the following:

```
GetEnumerator() As IEnumerator(Of T)
```

Thus, there is no way you can make such an assignment as this in the previous code, so you have no opportunity to put the wrong type of things into strings through objects, because objects doesn't have any method that takes an element into:

```
objects(3) = 3
```

So, here the assignment that hypothetically could work without issues:

```
Public objects As IEnumerable(Of Object) = strings
```

If you can enumerate through instances of System.Object and use the elements in the enumeration for some operations over System.Object, those operations should work, even if you enumerate through instances of System.String. Why? Because System.String is assignable to a System.Object, so you can pass a System.String parameter to an operation (method) expecting System.Object.