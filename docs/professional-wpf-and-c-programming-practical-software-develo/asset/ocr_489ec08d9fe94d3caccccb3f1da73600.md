Run app again, textBoxIncome and textBoxCode controls which inherits from same resource, as shown a follows.

![](bbox=[0.16, 0.15, 0.87, 0.47])

# 3. Application.Resources

Resources are not only applied in Window, but also requested by the order found within the Application if you declare the Resource in App.xaml and reference them from within WPF app.

In order to make sure any resource that you reference is defined earlier within the resources collection than where that resource is then requested.

> Note: It is valid if you specify using the template for a Control from ControlTemplate in Control.Resources or Window.Resources or Application.Resources.

ComboBox are slightly different in some specialty properties than other controls, they simply serve as a way to describe an interface to which a control must conform.

The following example shows a XAML code that references the application-level resource that the previous example defined. The resource is referenced by using a