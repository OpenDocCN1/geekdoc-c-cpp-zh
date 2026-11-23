![](bbox=[0.102, 0.092, 0.678, 0.415])

# FIGURE 26-21

In addition to the standard controls, you can also include custom controls. I created a new Activity Library project (`CustomActivities`) and added the `EncryptActivity` and `DecryptActivity` activities to that project. I then referenced that project from this one. If you look at the preceding XAML, you will see a new resource created pointing at that assembly. The activities are then loaded just as you load the standard activities.

All that remains is to create the new instance of the `WorkflowDesigner`, and insert it into the application:

```
Imports System.Activities
Imports System.Activities.Core.Presentation
Imports System.Activities.Presentation

Class MainWindow
    Public Sub New()
        InitializeComponent()

        ' load the standard control metadata (for the 'toolbox')
        Dim designerMeta As New DesignerMetadata
        designerMeta.Register()

        ' create the new design surface
        Dim designer As New WorkflowDesigner()
        ' adding a sequence as a default activity
        Designer.Load(New System.Activities.Statements.Sequence())

        ' add the designer into the app
        Designer.Border.Child = designer.View
        ' add the default property grid to the app
        PropertyGrid.Border.Child = designer.PropertyInspectorView
    End Sub
End Class
```

Code snippet from RehostingDesigner

The `DesignerMetadata` class provides the information used by the designer to display the controls on the design surface. If you fail to register this class first, the designer won't be able to draw the appropriate designers for each control.