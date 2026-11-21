# # How to work with delegates and events

In addition to fields, properties, indexers, methods, and constructors, a class can also define delegates and events.

# ## How to define and use a delegate

Figure 13-5 shows how to define and use a delegate. A delegate is created from a class and can refer to methods with a specific return type and parameter list, which form the signature of the delegate. In many cases, you’ll use delegates to wire event handlers to events. However, you can also use delegates without events. The example shown in this figure will help you understand how this works.

To define a delegate, you start by coding the public and delegate keywords followed by the return type, the name of the delegate, and the parameter list for the method. In this figure, for example, a delegate named ChangeHandler is defined in the ProductList class for a method with a void return type and a single ProductList parameter. Then, you can use that delegate with any method that has the same return type and parameter, which forms the signature of the delegate.

In this figure, the PrintToConsole method has the same signature as the ChangeHandler delegate. As you can see, this method is coded in the main form for the application, and it’s called whenever the list of products in the product list changes.

To use the ChangeHandler delegate, you start by creating a delegate object. This works the same as instantiating any type of object. In this case, though, because the delegate is declared in the ProductList class, the name of the delegate is qualified with that class. You also specify the method that’s used by the delegate when you instantiate it. In this figure, that’s the PrintToConsole method. Note that the statement that creates the delegate object is coded at the class level so it can be accessed from anywhere in the class. Because of that, the method it uses is declared as static.

After you instantiate the delegate, you can call it and pass all arguments required by its method. In this example, just the ProductList object that’s required by the PrintToConsole method is passed. This causes all of the products in the product list to be printed to the console along with a message that indicates that the product list has changed.

Although the example that’s presented in this figure isn’t realistic, it should give you an idea of how delegates work. For example, instead of adding products and calling the delegate in the Load event handler for the form, you might have an event handler for the Click event of a button that adds the product the user enters on the form and then calls the delegate. More likely, though, you’ll use delegates to wire an event handler to an event as shown in the next figure.