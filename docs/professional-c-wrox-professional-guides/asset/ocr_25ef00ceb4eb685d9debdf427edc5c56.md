Sub itself is a full-fledged class that just happens to share the characteristics of the `Super` class. Don't worry about the word `public` for now — its meaning is explained later in this chapter. Figure 8-1 shows the simple relationship between `Sub` and `Super`. You can declare objects of type `Sub` just like any other object. You could even define a third class that subclasses `Sub`, forming a chain of classes, as shown in Figure 8-2.

`Sub` doesn't have to be the only subclass of `Super`. Additional classes can also subclass `Super`, effectively becoming siblings to `Sub`, as shown in Figure 8-3.

![](bbox=[0.13, 0.26, 0.6, 0.43])

# ## A Client's View of Inheritance

To a client, or another part of your code, an object of type `Sub` is also an object of type `Super` because `Sub` inherits from `Super`. This means that all the `public` methods and data members of `Super` _and_ all the `public` methods and data members of `Sub` are available.

Code that uses the subclass does not need to know which class in your inheritance chain has defined a method in order to call it. For example, the following code calls two methods of a `Sub` object even though one of the methods was defined by the `Super` class:

```
```
Sub mySub;
mySub.someMethod();
mySub.someOtherMethod();
```
```

It is important to understand that inheritance works in only one direction. The `Sub` class has a very clearly defined relationship to the `Super` class, but the `Super` class, as written, doesn't know anything about the `Sub` class. That means that objects of type `Super` do not support `public` methods and data members of `Sub` because `Super` is _not_ a `Sub`.

The following code will not compile because the `Super` class does not contain a public method called `someOtherMethod()`:

```
```
Super mySuper;
mySuper.someOtherMethod(); // BUG! Super doesn't have a someOtherMethod().
```
```

> > From the perspective of other code, an object belongs to its defined class as well as to any superclasses.