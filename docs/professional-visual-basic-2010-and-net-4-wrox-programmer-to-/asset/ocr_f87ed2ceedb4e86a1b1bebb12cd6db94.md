However, now your Customer is in trouble; you have said it is a PrintableObject, and you are now saying it is a Contact. You might be able to just derive Contact from PrintableObject (see Figure 3-19).

![](bbox=[0.51, 0.08, 0.88, 0.36])

The problem with this is that now Employee is also of type PrintableObject, even if it shouldn't be, but you are stuck because, unfortunately, you decided early on to go against intuition and say that a Customer is a PrintableObject.

This problem could be solved by multiple inheritance, which would enable Customer to be a subclass of more than one base class — in this case, of both Contact and PrintableObject. However, the .NET platform and Visual Basic do not support multiple inheritance in this way. An alternative is to use inheritance for the is-a relationship with Contact, and use multiple interfaces to enable the Customer object to act as a PrintableObject by implementing an IPrintableObject interface.

# Application versus Framework Inheritance

What you have just seen is how inheritance can accidentally cause reuse of code where no reuse was desired, but you can take a different view of this model by separating the concept of a framework from your actual application. The way you use inheritance in the design of a framework is somewhat different from how you use inheritance in the design of an actual application.

In this context, the word framework is being used to refer to a set of classes that provide base functionality that isn't specific to an application, but rather may be used across a number of applications within the organization, or perhaps even beyond the organization. The .NET Framework base class library is an example of a very broad framework you use when building your applications.

The PrintableObject class discussed earlier, for example, may have little to do with your specific application, but may be the type of thing that is used across many applications. If so, it is a natural candidate for use as part of a framework, rather than being considered part of your actual application.

![](bbox=[0.59, 0.58, 0.88, 0.7])

Framework classes exist at a lower level than application classes. For example, the .NET base class library is a framework on which all .NET applications are built. You can layer your own framework on top of the .NET Framework as well (see Figure 3-20).

If you take this view, then the PrintableObject class wouldn't be part of your application at all, but part of a framework on which your application is built. If so, then the fact that Customer is not a specific class of PrintableObject does not matter as much, as you are not saying that it is such a thing, but rather that it is leveraging that portion of the framework's functionality.

To make all this work requires a lot of planning and forethought in the design of the framework itself. To see the dangers you face, consider that you might want to not only print objects, but also store them in a file. In that case, you might have not only PrintableObject, but also SavableObject as a base class.

The question is, what do you do if Customer should be both printable and savable? If all printable objects are savable, you might have the result shown in Figure 3-21.

![](bbox=[0.63, 0.78, 0.88, 0.95])