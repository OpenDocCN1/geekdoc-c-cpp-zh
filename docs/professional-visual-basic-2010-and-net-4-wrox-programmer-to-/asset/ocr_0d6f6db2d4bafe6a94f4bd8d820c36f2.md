One other piece of code worth mentioning is the return value for this method, and how it is created. In order to return arrays of a specific type (rather than return actual collections from a method), you must either know the actual size to initialize the array or use the List generic type or the older ArrayList. These classes behave like the Visual Basic 6.0 Collection class, which enables you to add items, and grows as needed. They also have a handy method that enables you to convert the array into an array of any type, you can see this in the return statement. The ArrayList requires you to do a bit more work. If you want to use an ArrayList for this method, then you must identify the type of array you'd like to return. The resulting return statement would look like this using an ArrayList: Return ReturnToArray(GetType(String))

+   6. The ProcessRequest method parses the stream returned from the server and converts it into an array of items. Note that this is slightly simplified; in a real application, you would likely want to return it to an array of objects, where each object provides access to the definition and the URL of the site providing it:

```
Private Sub ParseResponse(ByVal Input As System.IO.Stream, _
    ByRef output As List(Of String))
    'definitions are in lines beginning with <p>Definitions for...
    Dim reader As New StreamReader(Input)
    Dim work As String = reader.ReadToEnd
    Dim blockStart As String = "<p>Definitions of"
    Dim pos As Integer = work.IndexOf(blockStart)
    Dim temp As String
    Dim tempAs As String
    Do
        pos = work.IndexOf("<li>", pos + 1)
        If pos > 0 Then
            posEnd = work.IndexOf("</br>", pos)
            temp = work.Substring(pos + 4, posEnd - pos - 4)
            output.Add(tempDefinition(temp))
            pos = posEnd + 1
        End If
    Loop While pos > 0
End Sub
```

The code is fairly simple, using the time-honored tradition of screen scraping — processing the HTML of a page to find the section you need and then removing the HTML to produce the result.

+   7. The last part of the GoogleClient class is the ParseDefinition method that cleans up the definition, removing the link and other HTML tags:

```
Private Function ParseDefinition(ByVal Input As String) As String
    Dim result As String = ""
    Dim lineBreak As Integer
    lineBreak = input.IndexOf("<br>")
    If lineBreak > 0 Then
        result = input.Substring(0, input.IndexOf("<br>"))
    Else
        result = input
    End If
    Return result.Trim
End Function
```

+   8. Now, with the class in hand, you can create a client to use it. In this case, you'll create a simple text editor that adds the capability to retrieve definitions for words. Go back to the form created for the application and add controls as shown in Figure 29-2.