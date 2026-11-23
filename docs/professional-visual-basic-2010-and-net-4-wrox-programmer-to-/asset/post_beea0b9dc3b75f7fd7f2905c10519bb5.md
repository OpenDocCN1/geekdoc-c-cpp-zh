

```vb
TextBox1.Text &= "Time to concatenate strings: " &
    (Now()).Subtract(start).TotalMilliseconds().ToString() &
    " String length: " & strMemo.Length.ToString()
TextBox1.Text &= line & Environment.NewLine
```

Code snippet from Form1

This code does not perform well. For each assignment operation on the strMyString variable, the system allocates a new memory buffer based on the size of the new string, and copies both the current value of strMyString and the new text that is to be appended. The system then frees the previous memory that must be reclaimed by the garbage collector. As this loop continues, the new memory allocation requires a larger chunk of memory. Therefore, operations such as this can take a long time.

To illustrate this, you'll note that the code captures the start time before doing the 10,000 concatenations, and then within the print statement uses the DateTime.Subtract method to get the difference. That difference is returned as an object of type TimeSpan, between the start time and the print time. This difference is then expressed in milliseconds (refer to Figure 2-8).

However, .NET offers an alternative in the System.Text.StringBuilder object, shown in the following snippet.

```vb
start = Now()
Dim strBuilder = New System.Text.StringBuilder("A simple string")
For index = 1 To 1000000 '1 million times...
    strBuilder.Append("Making a much larger string")
Next
TextBox1.Text &= "Time to concatenate strings: " &
    (Now()).Subtract(start).TotalMilliseconds().ToString() &
    " String length: " & strBuilder.Length.ToString()
TextBox1.Text &= line & Environment.NewLine
End Sub
```

Code snippet from Form1

The preceding code works with strings but does not use the String class. The .NET class library contains the System.Text.StringBuilder class, which performs better when strings will be edited repeatedly. This class does not store strings in the conventional manner; it stores them as individual characters, with code in place to manage the ordering of those characters. Thus, editing or appending more characters does not involve allocating new memory for the entire string. Because the preceding code snippet does not need to reallocate the memory used for the entire string, each time another set of characters is appended it performs significantly faster.

Note that the same timing code is used in this snippet. However, for the StringBuilder, the loop executes one million times (versus ten thousand). Note the increase in the number of iterations was made in order to cause enough of a delay to actually show it requiring more than one or two milliseconds to complete. Even with 100 times the number of iterations, Figure 2-8 still illustrates that this is a much more efficient use of system resources.

Ultimately, an instance of the String class is never explicitly needed, because the StringBuilder class implements the ToString method to roll up all of the characters into a string. While the concept of the StringBuilder class isn't new, because it is available as part of the Visual Basic implementation, developers no longer need to create their own string memory managers.

## String Constants

If you ever have to produce output based on a string you'll quickly find yourself needing to embed certain constant values. For example, it's always useful to be able to add a carriage-return linefeed combination to trigger a new line in a message box. One way to do this is to learn the underlying ASCII codes and then embed these control characters directly into your String or StringBuilder object.

Visual Basic provides an easier solution for working with these: the Microsoft.VisualBasic.Constants class. The Constants class, which you can tell by its namespace is specific to Visual Basic, contains definitions for several standard string values that you might want to embed. The most common, of course, is Constants.vbCrLf, which represents the carriage-return linefeed combination. Feel free to explore this class for additional constants that you might need to manipulate string output.

## XML Literals

One of the main new features in Visual Basic 2008 was the introduction of XML literals. It is possible within Visual Basic to create a new variable and assign a block of well-formatted XML code to that string. This is being introduced here because it demonstrates a great example of a declaration that leverages Option Infer. Start by adding a new form to the VBPro.VS2010 project, accepting the default name of Form2. This new form will be called from the click event for the ButtonTest on Form1 using the code shown in the Sub XmlLiteral that follows.

```vb
Private Sub XmlLiteral()
    Form2.ShowDialog()
End Sub
```

Within the designer for Form2, drag a RichTextBox control onto the display area and set the control to dock within the parent container. This can be done from the Properties display or by using the Tasks context menu in the upper-right corner of the control. Next, double-click on the form to create an event handler for the window Load event. Within this event you will place the code to demonstrate XML literals. A separate window is being used in order to demonstrate the string formatting capabilities of XML literals, which do not work within a TextBox control.

This code starts by declaring a string variable called myString and setting this to a value such as “Hello World”. In the code block that follows, notice that the first Dim statement used does not include the “As” clause that is typically used in such declarations. The declaration of the myString variable relies on type inference:

```vb
Private Sub Form2_Load(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) _
    Handles MyBase.Load
    Dim myString = Embedded string variable data, *
    Dim myXmlElement = <XmlNode attribute="1">This is formatted text.
    Embedded carriage returns will be kept.
    These lines will print separately.
    Whitespace will also be maintained.
    <%= myString %>
    </XmlNode>
    RichTextBox1.Text = myXmlElement.ToString() &
    Environment.NewLine & Environment.NewLine
    RichTextBox1.Text = myXmlElement.Value.ToString()
End Sub
```

Running this XmlLiteral Sub results in the output shown in Figure 2-9. Within this code, the compiler recognizes that this newly declared variable is being assigned a string, so the variable is automatically defined as a string. After the first variable is declared on the first line of the code block, the second line of code is made up the remainder of the code block, which you may notice spans multiple lines without any line-continuation characters.

The second Dim statement declares another new variable, but in this case the variable is set equal to raw XML. Note that the “<” is not preceded by any quotes in the code. Instead, that angle bracket indicates that what follows will be a well-formed XML statement. At this point the Visual Basic compiler stops treating what you have typed as Visual Basic code and instead reads this text as XML. Thus, the top-level node can be named, attributes associated with that node can be defined, and text can be assigned to the value of the node. The only requirement is that the XML be well formed, which means you need to have a closing declaration, the last line in the preceding code block, to end that XML statement.

![](img/855329d412afe94041d9d66af91073f1_134_0.png)

By default, because this is just an XML node and not a full document, Visual Basic infers that you are defining an `XMLElement` and will define the `myXMLElement` variable as an instance of that class. Beyond this, however, there is the behavior of your static XML. Note that the text itself contains comments about being formatted. That’s because within your static XML, Visual Basic automatically recognizes and embeds literally everything. Thus, the name `XML literal`. The text is captured as is, with any embedded white space or carriage returns/linefeeds captured. The other interesting capability is shown on the line that reads as follows:

```
<%= myString %>
```

This is a shorthand declaration that enables you to insert the value of the variable `myString` into your literal XML. In this case, `myString` is set on the preceding line, but it could easily be an input parameter to a method that returns an XML element. When you run this code, the current value of `myString` will be inserted into your XML declaration.

Two statements display the output shown in Figure 2-9 from your XML element. Two different statements displaying the contents of the XML element as a string appear, because each results in slightly different output.

The first statement on the second line instructs the XML element object to return a string representing itself. As such, the XML element will return all of the content of that object, including the raw XML itself. The second output has output the XML element to a string that only reflects the value of the data defined for that element. Note that if the basic `XMLElement` you defined in the previous code block had any nested XML elements, then these would be considered part of the contents of your XML element, and their definitions and attributes would be output as part of that statement.

As shown in Figure 2-9, the result of this output is that the first block of text includes your custom XML node and its attribute. Not only do you see the text that identifies the value of the XML, you also see that actual XML structure. However, when you instead print only the value from the XML block, what you see is in fact just that text. Note that `XML` has embedded the carriage returns and left-hand white space that was part of your XML literal so that your text appears formatted. With the use of `XML` literals, you “literally” have the capability to replace the somewhat cryptic `String.Format` method call with a very explicit means of formatting an output string.

## The DBNull Class and IsDBNull Function

When working with a database, a value for a given column may not be defined. For a reference type this isn’t a problem, as it is possible to set reference types to `Nothing`. However, for value types, it is necessary to determine whether a given column from the database or other source has an actual value prior to attempting to assign a potentially null value. The first way to manage this task is to leverage the `DBNull` class and the `IsDBNull` function. This class is part of the `System` namespace, and you reference it as part of a comparison. The `IsDBNull` function accepts an object as its parameter and returns a Boolean that indicates whether the variable has been initialized. The following snippet shows two values, one a string being initialized to `Nothing` and the other being initialized as `DBNull.Value`:

```vb
Private Sub NullValues()
    Dim strNothing As String = Nothing
    Dim objNothing As Object = DBNull.Value
    TextBox1.Text = ""
    If IsDBNull(strNothing) Then
        TextBox1.Text = "But strNothing is not the same as Null. "
    End If
    If System.DBNull.Value.Equals(objNothing) Then
        TextBox1.Text &= "objectNull is null. " & Environment.NewLine
    End If
End Sub
```

