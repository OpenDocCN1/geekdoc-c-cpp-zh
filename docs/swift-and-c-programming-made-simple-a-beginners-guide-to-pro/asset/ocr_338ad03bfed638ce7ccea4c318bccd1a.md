```
public class PublicClass {
    internal var internalProperty: String
    private var privateProperty: Int

    public init() {
        internalProperty = "Internal"
        privateProperty = 10
    }

    fileprivate func privateMethod() {
        print("This is a private method.")
    }
}
```

```
let publicObject = PublicClass()
print(publicObject.internalProperty) // Output: Internal
...
```

In this code snippet, we have a `PublicClass` with different access control modifiers applied. The `internalProperty` can be accessed within the module, but not from outside. The `privateProperty` is restricted to the class itself.

# ## Conclusion