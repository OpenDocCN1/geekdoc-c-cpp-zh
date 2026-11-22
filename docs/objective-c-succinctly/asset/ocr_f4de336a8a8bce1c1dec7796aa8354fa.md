+   - readonly – Make the property read-only, meaning only a getter will be synthesized. By default, properties are read-write. This cannot be used with the setter attribute.
+   - nonatomic – Indicate that the accessor methods do not need to be thread safe. Properties are atomic by default, which means that Objective-C will use a lock/retain (described in the next chapter) to return the complete value from a getter/setter. Note, however, that this does not guarantee data integrity across threads—merely that getters and setters will be atomic. If you’re not in a threaded environment, non-atomic properties are much faster.

A common use case for customizing getter names is for Boolean naming conventions. Many programmers like to prepend is to Boolean variable names. This is easy to implement via the getter attribute:

```
@property (getter=isEmployed) BOOL employed;
```

Internally, the class can use the employed variable, but other objects can use the isEmployed and setEmployed accessors to interact with the object:

```
Person *frank = [[Person alloc] init];
[frank setName:@"Frank"];
[frank setEmployed:YES];
if ([frank isEmployed]) {
    NSLog(@"Frank is employed");
} else {
    NSLog(@"Frank is unemployed");
}
```

Many of the other property attributes relate to memory management, which will be discussed in the upcoming section. It’s also possible to apply multiple attributes to a single property by separating them with commas:

```
@property (getter=isEmployed, readonly) BOOL employed;
```

# Dot Syntax

In addition to getter/setter methods, it’s also possible to use dot notation to access declared properties. For C# developers, this should be much more familiar than Objective-C’s square-bracket messaging syntax:

```
Person *frank = [[Person alloc] init];
frank.name = @"Frank"; // Same as [frank setName:@"Frank"];
NSLog(@"%@", frank.name); // Same as [frank name];
```

Note this is just a convenience—it translates directly to the getter/setter methods described previously. Dot notation cannot be used for instance methods.