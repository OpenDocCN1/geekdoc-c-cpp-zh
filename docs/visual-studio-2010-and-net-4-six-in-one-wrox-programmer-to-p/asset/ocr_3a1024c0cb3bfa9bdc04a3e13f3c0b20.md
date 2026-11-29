You may wonder why it is useful to have two constructs for the same task. Well, there is an important difference between the `Import` property and `ImportingConstructor` approach.

When you use the `Import` property, first the declaring class is instantiated with the default constructor, and then MEF assigns the imported value to the property. This means that you cannot use the property's value in the constructor body. Contrast this to instantiating the class with an `ImportingConstructor`. This means you are able to use the imported values, because those are passed as constructor parameters.

# Lazy Instantiation

As you learned earlier, during composition of a part, an import will trigger the instantiation of a part (or parts) that expose the necessary exports required for the original requested part. In the case of imported properties and fields, this means that their values are set before they are used. In many situations, it may happen that the properties are not used at all, or are used later after their original construction. If the instantiation of property values is expensive (takes a relatively long time, consumes many CPU cycles, holds a large amount of resources, and so on), it is a good approach to delay this instantiation — and prevent the recursive composition down the graph.

MEF supports a feature called lazy instantiation. To use it, all you must do is to import a type `System.Lazy<T>` instead of `T` directly. For example, the `UserGreetings` class in Listing 10-25 could be implemented with lazy instantiation:

```
[Export(typeof(IGreetings))]
class UserGreeting : IGreetings
{
    [Import]
    Lazy<IContextInfo> ContextInfo { get; set; }

    public string SayHello()
    {
        string userName;
        var props = ContextInfo.Value.GetContextInfo();
        props.TryGetValue("UserName", out userName);
        return "Hello " + userName ?? "<None>";
    }
}
```

As you can see from the `SayHello` method, in this case, the imported part behind `ContextInfo` is accessed through the `Value` property. The actual instantiation of the part is carried out when `Value` is first queried, and subsequent queries use that cached instance.

# Import Notification

There are situations where you need an explicit notification about the fact that all imports have been satisfied and you can safely use them (such a situation is known as `recomposition`, and will be discussed shortly). In this case, you must implement the `IPartImportsSatisfiedNotification` interface that has only one method named `OnImportsSatisfied`.