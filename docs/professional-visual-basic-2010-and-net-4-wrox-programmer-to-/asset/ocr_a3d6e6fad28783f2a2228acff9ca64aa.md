To call this method from the btnDictionary_Click method, add this code:

```
Private Sub SampleDict()
    Dim data As New Generic.Dictionary(Of Integer, String)
    Dim info As New Generic.Dictionary(Of Guid, Date)
    data.Add(5, "Bill")
    data.Add(1, "Jonathan")
    For Each item As KeyValuePair(Of Integer, String) In data
        TextBoxOutput.AppendText("Data: " & item.Key & " , " &
            item.Value)
        TextBoxOutput.AppendText(Environment.NewLine)
    Next
    TextBoxOutput.AppendText(Environment.NewLine)
    For Each item As KeyValuePair(Of Guid, Date) In info
        info.Add(Guid.NewGuid, Now)
    Next
    TextBoxOutput.AppendText(Environment.NewLine)
    Dim results As Generic.Dictionary(Of Integer, String)
    results = LoadData()
    For Each item As KeyValuePair(Of Integer, String) In results
        TextBoxOutput.AppendText("Results: " & item.Key & " , " &
            item.Value)
        TextBoxOutput.AppendText(Environment.NewLine)
    Next
    TextBoxOutput.AppendText(Environment.NewLine)
End Sub
```

The results of running this code are shown in Figure 8-3.

![](bbox=[0.1, 0.55, 0.72, 0.86])

# FIGURE 8-3

This works because both the return type of the function and the type of the data variable are exactly the same. Not only are they both generic.Dictionary derivatives, they have exactly the same types in the declaration.