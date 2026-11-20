```
[[self class] availableCoupons]
```

ensures that the correct version of availableCoupons is called for both:

```
[[Coupon alloc] init]
```

and:

```
[[NewCoupon]alloc init]
```

# Summary

Objective-C classes are objects and have methods, called class methods. The key things to remember about class objects and class methods are:

+   - Class methods are indicated by a declaration that begins with a + rather than a -.
+   - You use the class name or a pointer to the class object as the message receiver when you invoke a class method.
+   - A pointer to the class object can be stored in a variable of type Class.
+   - Class objects do not have instance variables, and they cannot use the instance variables or methods of an instance of the class.
+   - The most common class method is alloc, which is a factory method that creates instances of the class.
+   - The second most common use for class methods is for convenience constructors. Convenience constructors return initialized instances of the class.
+   - The functionality of class variables can be duplicated using static variables, but extra work is required to subclass a class that uses external variables.

# Exercises

+   1. Create a class, Train, and a subclass, BulletTrain, of your original class. (The classes don't have to do anything for the purposes of this exercise.)
+      - Write a convenience constructor for Train that will be inherited by BulletTrain.
+      - Write a small program that gets an instance of Train and an instance of BulletTrain, using the convenience constructor in both cases.
+      - Log the returned instances to prove that your convenience constructor functions properly.

+   2. Assume that you have an abstract class, Dog, with subclasses AmericanDog, JapaneseDog, and ItalianDog. You are asked to write a small piece of code that logs the sound of a Dog barking. What is wrong with the following code (this is a design question, not a syntax question):