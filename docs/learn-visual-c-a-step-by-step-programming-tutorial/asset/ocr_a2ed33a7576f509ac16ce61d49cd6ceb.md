```
return widgetSize;
}
set
{
    if (value >= 5 & value <= 40) {
        widgetSize = value;
    }
    else
    {
        System.Windows.Forms.MessageBox.Show("Bad widget size!"); }
}
}
```

Notice how the validation works – a message box will appear if a bad value is selected.

Return to the WidgetExample.cs code and make the shaded change (use a bad color): private void frmWidget_Load(object sender, EventArgs e) {

```
Widget myWidget;
myWidget = new Widget();
myWidget.WidgetColor = "green";
myWidget.WidgetSize = 15;
txtWidget.Text = "Color is " + myWidget.WidgetColor; txtWidget.Text += "\nSize is " +
myWidget.WidgetSize.ToString(); }
```

Rerun the application and this message box announcing a bad color property should appear:

![](bbox=[0.0, 0.63, 0.2, 0.75])

Reset the color property to a proper value, change the size property to a bad value and make sure its validation also works.

We suggest that, except in very simple classes, you always use the accessor approach to setting and getting properties. This approach, though a little more complicated, allows the most flexibility in your application. Using the accessor approach, you can also make properties read-only and write-only. Consult the Visual C# on-line help system for information on doing this.