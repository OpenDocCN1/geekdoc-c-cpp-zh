# Property Access Modifiers

In the preceding example you marked a method with an initial underscore to say, “Don’t use this method outside this class.” Swift has three property access modifiers—that is, three ways of forcing the use of a method into a context:

+   - private entities can be accessed only from within the source file in which they are defined.
+   - internal entities can be accessed anywhere within the target where they are defined.
+   - public entities can be accessed from anywhere within the target and from any other context that imports the current target’s module.

Without a property access modifier applied, functions are internal. Meaning that if you don’t write public or private or internal on the function, it will operate as if you wrote internal.

In the earlier example it would be more appropriate to change the method _spinWheels to be private and change the name to just spinWheels. You should do this even though you are working in the playground so that private won’t restrict access because it’s all in the same file.

# Type (Static) Methods

In Swift you have instance methods, and you have type methods. Whereas instance methods work on the instance of class, type methods work on the class itself. If you made an instance of the Car class and you created a type method, you would not be able to use it on the instance of the Car class. These methods are only for the class itself. To add a type method to a class, you use the keyword class. To add a type method to a struct, you use the keyword static, as shown here:

Click here to view code image

```
class Car {
    var name = "Ford"
    var distance = 0

    class func getCarVersion() -> String {
        return "5.0.1"
    }
}

var carl = Car()
print(carl.distance)
Car.getCarVersion()
```

Notice that if you want to access the car version, you call the method on the Car class itself. You may see these types of methods used on utilities and in various other situations.