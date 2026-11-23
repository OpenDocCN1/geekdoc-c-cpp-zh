

```
Me.btnSayHello.UseVisualStyleBackColor = True
```

C#

```csharp
this.btnSayHello.Location = new System.Drawing.Point(12, 12);
this.btnSayHello.Name = "btnSayHello";
this.btnSayHello.Size = new System.Drawing.Size(100, 23);
this.btnSayHello.TabIndex = 0;
this.btnSayHello.Text = "Say Hello!";
this.btnSayHello.UseVisualStyleBackColor = true;
```

> NOTE
> For Web and WPF applications, the properties set in the Properties window are persisted as markup in the .aspx or .xaml file, respectively. As with the Windows forms designer, only those values in the Properties window that have been set are persisted into markup.

In addition to displaying properties for a selected item, the Properties window also provides a design experience for wiring up event handlers. The Properties window on the left side of Figure 2-24 illustrates the event view that is accessible via the lightning bolt button at the top of the Properties window. In this case, you can see that there is an event handler for the click event. To wire up another event, you can either select from a list of existing methods via a drop-down list in the value column, or you can double-click the value column. This creates a new event-handler method and wires it up to the event. If you use the first method you notice that only methods that match the event signature are listed.

![](img/4b094f2fedf2a850ca45ab75a3c83389_104_0.png)

### FIGURE 2-24

Certain components, such as the DataGridView, expose a number of commands, or shortcuts, which can be executed via the Properties window. On the right side of Figure 2-24 you can see two commands for the DataGridView: Edit Columns and Add Column. When you click either of these command links, you are presented with a dialog for performing that action. If the commands are not immediately visible, right-click the Properties window and select Commands from the context menu.

If the Properties window has only a small amount of screen real estate, it can be difficult to scroll through the list of properties. If you right-click in the property grid, you can uncheck the Command and Description options to hide these sections of the Properties window.

## Extending the Properties Window

You have just seen how Visual Studio 2017 highlights properties that have changed by boldfacing the value. The question that you need to ask is, “How does Visual Studio 2017 know what the default value is?” The answer is that when the Properties window interrogates an object to determine what properties to display in the property grid, it looks for a number of design attributes. These attributes can be used to control which properties are displayed, the editor that is used to edit the value, and what the default value is. To show how you can use these attributes on your own components, start with adding a simple automatic property to your component:

VB

```vbnet
Public Property Description As String
```

C#

```csharp
public string Description { get; set; }
```

### The Browsable Attribute

By default, all public properties display in the property grid. However, you can explicitly control this behavior by adding the Browsable attribute. If you set it to false the property does not appear in the property grid:

VB

```vbnet
<System.ComponentModel.Browsable(False)>
Public Property Description As String
```

C#

```csharp
[System.ComponentModel.Browsable(false)]
public string Description { get; set; }
```

### DisplayName Attribute

The DisplayName attribute is somewhat self-explanatory; it enables you to modify the display name of the property. In our case, we can change the name of the property as it appears in the property grid from Description to VS2017 Description:

VB

```vbnet
<System.ComponentModel.DisplayName("VS2017 Description")>
Public Property Description As String
```

C#

```csharp
[System.ComponentModel.DisplayName("VS2017 Description")]
public string Description { get; set; }
```

### Description

In addition to defining the friendly or display name for the property, it is also worth providing a description, which appears in the bottom area of the Properties window when the property is selected. This ensures that users of your component understand what the property does:

VB

```vbnet
<System.ComponentModel.Description("My first custom property")> Public Property Description As String
```

C#

```csharp
[System.ComponentModel.Description("My first custom property")] public string Description { get; set; }
```

### Category

By default, any property you expose is placed in the Misc group when the Properties window is in grouped view. Using the Category attribute, you can place your property in any of the existing groups, such as Appearance or Data, or a new group if you specify a group name that does not yet exist:

VB

```vbnet
<System.ComponentModel.Category("Appearance")> Public Property Description As String
```

C#

```csharp
[System.ComponentModel.Category("Appearance")] public string Description { get; set; }
```

### DefaultValue

Earlier you saw how Visual Studio 2017 highlights properties that have changed from their initial or default values. The DefaultValue attribute is what Visual Studio 2017 looks for to determine the default value for the property:

VB

```vbnet
Private Const cDefaultDescription As String = "<enter description>"
<System.ComponentModel.DefaultValue(cDefaultDescription)>
Public Property Description As String = cDefaultDescription
```

C#

```csharp
private const string cDefaultDescription = "<enter description>";
private string mDescription = cDefaultDescription;
[System.ComponentModel.DefaultValue(cDefaultDescription)]
public string Description
{
    get
    { return mDescription; }
    set
    { mDescription = value; }
}
```

In this case, if the value of the `Description` property is set to "<enter description>", Visual Studio 2017 removes the line of code that sets this property. If you modify a property and want to return to the default value, you can right-click the property in the Properties window and select Reset from the context menu.

> NOTE
> 
> *The `DefaultValue` attribute does not set the initial value of your property. It is recommended that if you specify the `DefaultValue` attribute you also set the initial value of your property to the same value, as done in the preceding code.*

### AmbientValue

One of the features we all take for granted but that few truly understand is the concept of ambient properties. Typical examples are background and foreground colors and fonts. Unless you explicitly set these via the Properties window, they are inherited — not from their base classes, but from their parent control. A broader definition of an ambient property is a property that gets its value from another source. Like the `DefaultValue` attribute, the `AmbientValue` attribute is used to indicate to Visual Studio 2017 when it should not add code to the designer file. Unfortunately, with ambient properties you can't hard-code a value for the designer to compare the current value against because it is contingent on the property's source value. Because of this, when you define the `AmbientValue` attribute, this tells the designer that it needs to look for a function called `ShouldSerializePropertyName`. For example, in our case, the designer would look for a method called `ShouldSerializeDescription`. This method is called to determine if the current value of the property should be persisted to the designer code file:

VB

```vbnet
Private mDescription As String = cDefaultDescription
<System.ComponentModel.AmbientValue(cDefaultDescription)>
Public Property Description As String
    Get
        If Me.mDescription = cDefaultDescription AndAlso
            Me.Parent IsNot Nothing Then
            Return Parent.Text
        End If
        Return mDescription
    End Get
    Set(ByVal value As String)
        mDescription = value
    End Set
End Property

Private Function ShouldSerializeDescription() As Boolean
    If Me.Parent IsNot Nothing Then
        Return Not Me.Description = Me.Parent.Text
    Else
        Return Not Me.Description = cDefaultDescription
    End If
End Function
```

C#

```csharp
private string mDescription = cDefaultDescription;
```

