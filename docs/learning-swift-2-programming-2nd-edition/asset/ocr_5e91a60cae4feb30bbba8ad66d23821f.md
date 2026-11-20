+   - A geolocation that defines latitude and longitude
+   - A geometric shape (like `CGRect`) that will contain width and height

All these structs are simple and contain only a few simple data values (you are not limited to geometric data). They often represent single values like a point or a rectangle.

# ## Forgot Your Pointer Syntax?

When working with C, C++, or Objective-C, you know that you use pointers to reference the address (that is, the location in memory) of some value. You do this in Objective-C by using an asterisk (*). When you create a variable or constant in Swift that references some instance you created, you are not directly accessing that memory address. It is similar to a pointer but not exactly the same. Either way, you never have to reference anything using a pointer syntax when writing Swift.

The reason value types are called value types is that they are passed around as actual values. Reference types are called so because they are passed around as references that point to the actual objects. It’s the difference between using cash and using checks. When you use cash, you are handing the person actual money (analogous to using value types). When you give someone a check, you are giving him not the cash itself but a piece of paper telling where to get the cash (analogous to using reference types). If you think about it, most people pass around money by reference rather than by value. They don’t usually deal with the cash itself; they deal with some reference to money.

# ## Property Observers

Property observers are a super-awesome feature built directly into Swift. They allow you to track and reply to changes of a property. You can add property observers to any property except lazy properties, which you won’t learn about here. Here’s how you create a basic property observer:

[Click here to view code image](link)

```
```swift
class Car {
    var name:String = "Honda" {
        willSet(newName) {
            print("About to set the new name to \(newName)")
        }
        didSet(oldName) {
            print("We just set 'name' to the new name \(name) from the old name \(oldName)")
        }
    }
}

var car1:Car = Car()
car1.name = "Ford"
// About to set the new name to Ford
// just set name to the new name Ford from the old name Honda
```
```

Notice that you add a pair of curly brackets at the end of the variable. Inside those curly brackets you add `willSet` and `didSet`. `willSet` will get called before the property is set. The parameter passed into the function is the new value that the property will be set to. `didSet` will get called after the property is set. The parameter passed into the function