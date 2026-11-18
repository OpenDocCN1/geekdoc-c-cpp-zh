will produce the following output, which confirms that all of our properties have been auto-initialized to their default values, as shown in the following figure:

![](bbox=[0.33, 0.21, 0.65, 0.31])

Figure 2.1: Auto-initialized struct properties

The next C# 11 feature that we will have a look at is generic attribute classes.

# Generic attributes

In C#, attribute classes are used for extending the functionality of classes and class members and adding metadata to them. For example, placing the Authorize attribute above a method in a Web API controller will ensure that the endpoint that this method represents will only be accessible by authenticated users. And passing some additional parameters into this attribute will apply even stricter authorization requirements to the endpoint.

All attribute classes inherit from System.Attribute class. By convention, the name of an attribute class should end with Attribute suffix, which can be stripped out when the attribute is applied in the code. For example, the previously-mentioned Authorize attribute is actually defined as AuthorizeAttribute at its source.

An attribute is placed above a class or a class member in square brackets. And the syntax for applying attributes to classes and class members is as follows:

```
[<attribute class name without Attribute suffix><optional: attribute properties in brackets>]
```

Just like any other class, attributes have methods, fields, and properties. But prior to C# version 11, they did not support generics. So, if you need to be able to pass any arbitrary type into an attribute class, the only way to do it is to pass it into the attribute constructor and store it in some field or property. But now, generic attributes have been added. And this has made things a lot simpler.

But why would you even want to pass an arbitrary type definition into an attribute class? Well, there are many scenarios where such an ability may be useful. For example, you may want to add some behavior to the attribute that is specific to the return data type of the class member that the attribute is placed on. And to make sure that the attribute can be applied anywhere, the type should be injectable at runtime.