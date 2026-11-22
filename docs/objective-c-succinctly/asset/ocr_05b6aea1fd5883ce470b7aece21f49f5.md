![](bbox=[0.215, 0.092, 0.785, 0.205])

Figure 31: Incomplete implementation warning for Person <CoordinateSupport>

Likewise, a category can adopt a protocol by adding it after the category. For example, to tell the Person class to adopt the CoordinateSupport protocol in the Relations category, you would use the following line:

```
@interface Person(Relations) <CoordinateSupport>
```

And, if your class needs to adopt more than one protocol, you can separate them with commas:

```
@interface Person : NSObject <CoordinateSupport, SomeOtherProtocol>
```

# Advantages of Protocols

Without protocols, we would have two options to ensure both Ship and Person implemented this shared API:

+   1. Re-declare the exact same properties and methods in both interfaces.
+   2. Define the API in an abstract superclass and define Ship and Person as subclasses.

Neither of these options are particularly appealing: the first is redundant and prone to human error, and the second is severely limiting, especially if they already inherit from different parent classes. It should be clear that protocols are much more flexible and reusable, as they shield the API from being dependent on any particular class.

The fact that any class can easily adopt a protocol makes it possible to define horizontal relationships on top of an existing class hierarchy: