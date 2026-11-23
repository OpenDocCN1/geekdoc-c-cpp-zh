# Chapter 5: WPF Resources

Most objects in the WPF framework have a Resources collection. The Application object, Window, Button, and other WPF controls all have a Resources collection. Each resource in a resource dictionary must have a unique key.

A resource can be referenced as either a static resource or a dynamic resource. This is done by using either the StaticResource Markup Extension or the DynamicResource Markup Extension.

> Note: The links below are provided for further information of resource types: https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/xaml-resources

A markup extension is a feature of XAML whereby you can specify an object reference by having the markup extension process the attribute string and return the object to a XAML loader. Default is DynamicResource, you can change it.

When you define resources in XAML, you assign the unique key through the x:Key Directive. Typically, the key is a string; however, you can also set it to other object types by using the appropriate markup extensions

+   - Resources inside specify Control: Button.Resources, Label.Resources
+   - Resources inside specify parent Control: Grid.Resources and use for Button, Label...
+   - Resources inside Window: Window.Resources and use for Button, Label...
+   - Resources in App: Application.Resources and use for Button, Label...
+   - Resources in Resource Dictionary.xaml file.

Every WPF control there has a Resources property so you can specify the Resources and here they are.