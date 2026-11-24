# 8. Inheritance

In this chapter, you learn about one of the key principles that makes object-oriented programming so powerful. Through the concept of *inheritance*, you build on existing class definitions and customize them for your own applications.

# It All Begins at the Root

You learned about the idea of a parent class in Chapter 3, “Classes, Objects, and Methods.” A parent class can itself have a parent. The class that has no parent is at the top of the hierarchy and is known as a *root class*. In Objective-C, you can define your own root class, but it’s something you normally won’t want to do. Instead, you want to take advantage of existing classes. All the classes we’ve defined up to this point are descendants of the root class called `NSObject`, which you specified in your interface file like this:

```
@interface Fraction: NSObject
...
@end
```

The `Fraction` class is derived from the `NSObject` class. Because `NSObject` is at the top of the hierarchy (that is, there are no classes above it), it’s called a *root class*, as shown in Figure 8.1. The `Fraction` class is known as a *child class* or *subclass*.

![](bbox=[0.3, 0.48, 0.7, 0.6])

Figure 8.1 Root and subclass

From a terminology point of view, we can speak of classes, child classes, and parent classes. Analogously, we can talk about classes, subclasses, and superclasses. You should become familiar with both types of terminology.

Whenever a new class (other than a new root class) is defined, the class inherits certain things. For example, the (nonprivate) instance variables and the methods from the parent implicitly become part of the new class definition. That means the subclass can access these methods and instance variables, as if they were defined directly within the class definition.

Note that the instance variables that are to be accessed directly by a subclass must be declared in the interface section, and not in the implementation section as we have been doing throughout this book. Instance variables declared or synthesized in the implementation section are *private* instance variables and are not directly accessible by subclasses. Instead, you want to use their explicitly defined or synthesized getter and setter methods to access their values.

A simple example, albeit contrived, helps to illustrate this key concept of inheritance. Here’s a declaration for an object called `ClassA` with one method called `initVar` (and note that here we