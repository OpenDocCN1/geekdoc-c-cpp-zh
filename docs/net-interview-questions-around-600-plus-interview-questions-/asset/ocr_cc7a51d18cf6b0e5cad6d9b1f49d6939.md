```
Dim PobObject As Object
Dim PobButtons As New Windows.Forms.Button()
Pobtype = PobButtons.GetType()
For Each PobObject In Pobtype.GetMembers
    ListDisplay.Items.Add(PobObject.ToString())
Next
End Sub
End Class
```

> Note : Sample source code are compiled using VB.NET 2005.

![](bbox=[0.12, 0.29, 0.9, 0.62])

# Figure : 1.9 Sample reflection display

Sample source code uses reflection to browse through “Button” class of “Windows.Forms”. If you compile and run the program following is output as shown in “Sample Reflection Display”. Using reflection you can also dynamically invoke a method using “System.Type.InvokeMember”.

> Note : System.Type.InvokeMember is left as homework for readers. Believe me you will enjoy doing it yourself and the concept of reflection will be clearer.

# (P) What are different types of JIT?

> Note : This question can only be asked when the interviewer does not know what be wants. It was asked to me in one of interview and for 15 minutes be was roaming around the same question in order to get answer from me (requirement was for a simple database project). Beware of such companies and interviewers you can land up no where.