This list of options to leave the underscore means that you can actually omit underscores from every location where it seems natural. If you would like to see samples and more details about statements and line continuation, navigate to http://msdn.microsoft.com/en-us/library/865x40k4(VS.100).aspx.

Getting rid of the mandatory line continuation means that now you can break and indent your Visual Basic code easier than ever before.

# Auto-Implemented Properties

C# 3.0 introduced automatic properties in 2008. As a sign of co-evolution, Visual Basic 2010 also implements this feature — even better than C# did! Auto-implemented properties (the name is intentionally different from the C# terminology) enable you to quickly specify a property of a class without having to write code to Get and Set the property. When you write code for an auto-implemented property, the Visual Basic compiler automatically creates a private field to store the property variable, in addition to creating the associated Get and Set procedures.

The following code snippet shows an example defining several auto-implemented properties:

```
Public Class Order
    Public Property ID As Integer
    Public Property CustomerName As String = "Unknown"
    Public Property OrderDate As Date = DateTime.Now.Date
    Public Property Items As New List(Of OrderItem)
End Class

Public Class OrderItem
    ' ...
End Class
```

With auto-implemented properties, a property (including a default value) can be declared in a single line. Type inference also works, so if you provide a default value, the compiler infers the property type (assuming Option Infer On is used). Should you turn off type inference, properties with default values will have type of System.Object.

The Order class defines four properties, the last three with default values. While CustomerName and OrderDate explicitly define their types, the type of Items is inferred from the default value.

An auto-implemented property is equivalent to a property for which the property value is stored in a private field. When you declare an auto-implemented property, Visual Basic automatically creates a hidden private backing field to contain the property value. The backing field name is the auto-implemented property name preceded by an underscore (_). For example, the compiler generates the following code for the Items property:

```
Private _Items As List(Of OrderItem)
Public Property Items As List(Of OrderItem)
```