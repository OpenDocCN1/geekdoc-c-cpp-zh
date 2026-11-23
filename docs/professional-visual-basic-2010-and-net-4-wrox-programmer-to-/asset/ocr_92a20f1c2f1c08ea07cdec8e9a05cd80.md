The reason why this compiles is because Equals is defined on System.Object and is therefore universally available. This code could not use the + operator because that is not universally available.

To try out the SingleLinkedList class, add the following method, which can be called from the ButtonTest Click method:

```
Private Sub CustomList()
    Dim list As New SingleLinkedList(Of String)
    list.Add("Nikita")
    list.Add("Mikita")
    list.Add("Sena")
    list.Add("Benja")
    list.Add("Benjamin")
    list.Add("Abigail")
    list.Add("Jonathan")
    TextBoxOutput.Clear()
    TextBoxOutput.AppendText("Count: " & list.Count)
    TextBoxOutput.AppendText(Environment.NewLine)
    For index As Integer = 0 To list.Count - 1
        TextBoxOutput.AppendText("Item: " & list.Item(index))
        TextBoxOutput.AppendText(Environment.NewLine)
    Next
End Sub
```

Code snippet from Form1

When you run the code, you will see a display similar to Figure 8-5.

![](bbox=[0.1, 0.45, 0.72, 0.73])

FIGURE 8-5

# Other Generic Class Features

Earlier in the chapter, you used the Dictionary generic, which specifies multiple type parameters. To declare a class with multiple type parameters, you use syntax like the following:

```
Public Class MyCoolType(Of T, V)
    Private mValue As T
    Private mValue2 As V
    Public Sub New(ByVal value As T, ByVal data As V)
        mValue = value
        mData = data
    End Sub
End Class
```