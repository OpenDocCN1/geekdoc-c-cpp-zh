
![](img/4b094f2fedf2a850ca45ab75a3c83389_461_0.png)

### FIGURE 14-15

Returning to the other options in the menu shown in Figure 14-14, the Edit Resource option is used to edit a resource that has previously been assigned to the property’s value. The dialog that gets displayed depends on the type of property. For instance, a brush property, such as the one in the example, will display a color picker dialog. Any values that are edited through this editor will affect any other property that is bound to the edited resource.

The Convert to New Resource option takes the value of the current property and turns it into a resource, with options to place the resource at one of a number of different levels. When selected, a dialog similar to the one shown in Figure 14-16 appears.

![](img/4b094f2fedf2a850ca45ab75a3c83389_461_1.png)

### FIGURE 14-16

When a new resource is created, a XAML element is added to some part of the XAML file (or another XAML file). Along with specifying the name of the resource, you can also specify the level where it will be placed. At the bottom of Figure 14-16, you see radio buttons for Application, This Document, and Resource Dictionary. If Application is selected, the resource will be added to the App.xaml file. If you specify This Document, the resource will be created in the current XAML file. And if you select Resource Dictionary, the resource will be added to a separate XAML file created specifically to hold resources. Within this document, you can also select a more detailed level, starting from the top-level Window element down to the element whose property you are currently modifying. Regardless of where you put the resource, it can be reused in other places by referencing the unique key you give it.

When the resource has been created, the value of the property is automatically updated to use this resource. For example, using this option on the Background property of a control that has a value of #FF8888B7 defines the following resource in Window.Resources with the name BlueVioletBrushKey:

```
<SolidColorBrush
x:Key="BlueVioletBrushKey">#FF8888B7</SolidColorBrush>
```

The control will reference this resource as such:

```
Background="{StaticResource BlueVioletBrushKey}"
```

You can then apply this resource to other controls using the same means in XAML, or you can apply it by selecting the control and the property to apply it to, and using the Apply Resource option on the property marker menu described previously. In the designer you can find that (as with Windows Forms) double-clicking a control automatically creates an event handler for that control’s default event in the code-behind. You can also create event handlers for any of the control’s events using the Properties window as you would in Windows Forms. Clicking the lightning icon in the Properties window takes you to the Events view, as shown in Figure 14-17. This shows a list of events that the control can raise, and you can double-click the event to automatically create the appropriate event handler in the code-behind.

![](img/4b094f2fedf2a850ca45ab75a3c83389_463_0.png)

### FIGURE 14-17

> NOTE
> 
> For VB.NET developers, double-clicking the Button control or creating the event via the Properties window wires up the event using the Handles syntax. Therefore, the event handler is not assigned to the event as an attribute. If you use this method to handle the event, you won't see the event handler defined in the XAML for the control, and thus you can't use the Go To Definition menu (from Figure 14-6) when in the XAML editor to navigate to it.

## Data Binding Features

Data binding is an important concept in WPF, and is one of its core strengths. Data binding syntax can be a bit confusing initially, but Visual Studio 2017 makes creating data bound forms easy in the designer. Visual Studio 2017 helps with data binding in two ways: with the Create Data Binding option on a property in the Properties tool window, and the drag-and-drop data binding support from the Data Sources window. This section looks at these two options in turn.

In WPF you can bind to objects (which also include datasets, ADO.NET Entity Framework entities, and so on), resources, and even properties on other controls. So there are rich binding capabilities in WPF, and you can bind a property to almost anything you want. Hand-coding these complex binding expressions in XAML can be quite daunting, but the Data Binding editor enables you to build these expressions via a point-and-click interface.

To bind a property on a control, first select the control in the designer, and find the property you want to bind in the Properties window. Click the property marker icon, and select the Create Data Binding option. Figure 14-18 shows the window that appears.

![](img/4b094f2fedf2a850ca45ab75a3c83389_465_0.png)

### FIGURE 14-18

This window contains a number of options that help you create a binding: Binding Type, Data Source, Converter, and More Settings. Generally the first step is to define the Binding Type. This is a drop-down list that allows you to specify the type of binding that you want to create. The choices are as follows:

- Data Context: Uses the current data context for the element
- Data Source: Allows you use an existing data source in your project
- Element Name: Uses a property on an element elsewhere in your XAML
- Relative Source – Find Ancestor: Navigates up the hierarchy of XAML elements looking for a specific element
- Relative Source – Previous data: In a list or items controls, references the data context used by the previous element in the list
- Relative Source – Self: Uses a property on the current element
- Relative Source – Templated Parent: Uses a property defined on the template for the element
- Static Resource: Uses a statically defined resource in the XAML file

Depending on the option selected in the Binding Type, the area immediately below the combo box changes. For example, if you select Data Context, you will be presented with a list of the properties visible on the data context for the element. If you select Element Name, you see a list of the elements that are in your current XAML page (as shown in Figure 14-19). The details about what these and the other binding types do are specific to XAML and therefore not within the scope of the book. But ultimately, the purpose of the binding type and the other controls is to allow you to specify not only the type of binding to use but also the path to the data.

![](img/4b094f2fedf2a850ca45ab75a3c83389_467_0.png)

### FIGURE 14-19

The Converter section is where any value converter can be specified. The value converter is a class (one that implements the IValueConverter interface) that converts data as it moves back and forth from the data source and the bound property.

Finally, there is the More Settings option. These settings allow you to configure properties related to the binding that are not directly related to where the property value is coming from. Figure 14-20 illustrates these configuration settings.

![](img/4b094f2fedf2a850ca45ab75a3c83389_468_0.png)

### FIGURE 14-20

As you can see, this binding expression builder makes creating the binding expression much easier, without requiring you to learn the data binding syntax. This is a good way to learn the data binding syntax because you can then see the expression produced in the XAML.

Now you will look at the drag-and-drop data binding features of Visual Studio 2017. The first step is to create something to bind to. This can be an object, a dataset, or an ADO.NET Entity Framework entity, among many other binding targets. For this example, you create an object to bind to. Create a new class in your project called ContactViewModel, and create a number of properties on it such as FirstName, LastName, Company, Phone, Fax, Mobile, and Email (all strings).

> NOTE
> 
> The name of your object is called ContactViewModel because it is acting as your ViewModel object, which pertains to the Model-View-ViewModel (MVVM) design pattern mentioned earlier. This design pattern will not be fully fleshed out in this example, however, to reduce its complexity and save potential confusion.

Now compile your project. (This is important or otherwise the class won't appear in the next step.) Return to the designer of your form, and select Add New Data Source from the Data Sources window
