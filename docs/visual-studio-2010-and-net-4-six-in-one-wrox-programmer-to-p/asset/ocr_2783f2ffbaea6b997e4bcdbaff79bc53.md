```
{
    New Dog With (.NickName = "Spike", .Age = 3),
    New Dog With (.NickName = "Murray", .Age = 12),
    New Dog With (.NickName = "Peach", .Age = 2)
}
```

```
Dim Macaws As New List(Of Macaw) From
{
    New Macaw With (.NickName = "Georgey", .Age = 32),
    New Macaw With (.NickName = "Bella", .Age = 4),
    New Macaw With (.NickName = "Grey", .Age = 11)
}
```

```
Sub Main()
    Dim macawsToDogs = TransformMacawTo(Macaws, AddressOf TransformToDog)
    Dim macawsToEagles = TransformMacawTo(Macaws, AddressOf TransformToEagle)
    Dim dogsToEagles = TransformDogTo(Dogs, AddressOf TransformToEagle)
End Sub
```

```
Private Function TransformMacawTo(
    ByVal pets As IEnumerable(Of Macaw),
    ByVal transformation As Func(Of Macaw, Pet)) As IEnumerable(Of Pet)

    Dim result As New List(Of Pet)
    For Each pet In pets
        result.Add(transformation(pet))
    Next
    Return result
End Function
```

```
Private Function TransformDogTo(
    ByVal pets As IEnumerable(Of Dog),
    ByVal transformation As Func(Of Dog, Pet)) As IEnumerable(Of Pet)

    Dim result As New List(Of Pet)
    For Each pet In pets
        Next
    Return result
End Function
```

```
Private Function TransformToDog(ByVal macaw As Macaw) As Dog
    Return New Dog With (.NickName = macaw.NickName, .Age = macaw.Age)
End Function
```

```
Private Function TransformToEagle(ByVal pet As Pet) As Eagle
    Return New Eagle With (.NickName = pet.NickName, .Age = pet.Age)
End Function
```

```
End Module
```