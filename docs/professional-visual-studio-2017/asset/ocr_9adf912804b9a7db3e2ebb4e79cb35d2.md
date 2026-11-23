try to use a Button or DropDownList control, your page throws an exception at run time.

You can create a View in a number of ways, but the easiest is to right-click the title of the action method and select Add View, which brings up the Add View dialog, as shown in Figure 17-5.

![](bbox=[0.14, 0.21, 0.85, 0.54])

# FIGURE 17-5

NOTE
You can use the shortcut Ctrl+M, Ctrl+V when the cursor is inside an action method to open the Add View dialog as well.

This dialog contains a number of options. By default, the name is set to match the name of the action method. If you change this, you need to change the constructor of the View to include the view name as a parameter. There are a number of templates available as well. If you select an option other than empty, you have the ability to strongly type the view by choosing the model class from the dropdown. For this example, select the List template and then choose Product (MVCApplication) from the Model Class dropdown. If you don't see the