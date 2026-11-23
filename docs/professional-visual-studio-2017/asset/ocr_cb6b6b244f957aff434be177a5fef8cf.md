![](bbox=[0.246, 0.089, 0.752, 0.339])

# FIGURE 14-20

As you can see, this binding expression builder makes creating the binding expression much easier, without requiring you to learn the data binding syntax. This is a good way to learn the data binding syntax because you can then see the expression produced in the XAML.

Now you will look at the drag-and-drop data binding features of Visual Studio 2017. The first step is to create something to bind to. This can be an object, a dataset, or an ADO.NET Entity Framework entity, among many other binding targets. For this example, you create an object to bind to. Create a new class in your project called ContactViewModel, and create a number of properties on it such as FirstName, LastName, Company, Phone, Fax, Mobile, and Email (all strings).

> NOTE
> 
> The name of your object is called ContactViewModel because it is acting as your ViewModel object, which pertains to the Model-View-ViewModel (MVVM) design pattern mentioned earlier. This design pattern will not be fully fleshed out in this example, however, to reduce its complexity and save potential confusion.

Now compile your project. (This is important or otherwise the class won't appear in the next step.) Return to the designer of your form, and select Add New Data Source from the Data Sources window