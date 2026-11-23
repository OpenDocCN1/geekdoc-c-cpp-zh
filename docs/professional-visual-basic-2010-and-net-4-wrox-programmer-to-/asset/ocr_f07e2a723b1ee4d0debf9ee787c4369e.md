Finish the wizard. The Customer class will be displayed as an available data source, as shown in Figure 3-12, if you are working in Design view.

Click on Customer in the window. Customer should change its display to a combo box. Open the combo box and change the selection from DataGridView to Details. This way, you get a details view of the object on your form. Open the designer for Form1 and drag the Customer class from the Data Sources window onto the form. The result should look something like the dialog shown in Figure 3-13.

![](bbox=[0.09, 0.32, 0.3, 0.47])

# FIGURE 3-12

![](bbox=[0.4, 0.21, 0.75, 0.47])

# FIGURE 3-13

All you need to do now is add code to create an instance of the Customer class to act as a data source for the form. Double-click on the form to bring up its code window and add the following code:

```
Public Class Form1
    Private Sub Form_Load(ByVal sender As System.Object, _
        ByVal e As System.EventArgs) Handles MyBase.Load _
        Me.CustomerBindingSource.DataSource = New Customer()
    End Sub
End Class
```

# Code snippet from Form1

You are using the ability of Windows Forms to data bind to a property on an object. You learn more about data binding later. For now, it is enough to know that the controls on the form are automatically tied to the properties on your object.

Now you have a simple user interface (UI) that both displays and updates the data in your Customer object, with that object providing the UI developer with an abstract representation of the customer. When you run the application, you will see a display like the one shown in Figure 3-14.

Here, you have displayed the pre-generated ID value, and have entered values for Name and Phone directly into the form.

![](bbox=[0.62, 0.71, 0.88, 0.91])

# FIGURE 3-14