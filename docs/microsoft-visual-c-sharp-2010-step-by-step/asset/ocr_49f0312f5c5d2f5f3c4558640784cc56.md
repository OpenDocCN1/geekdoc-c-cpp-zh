That's the boring bit. What is more interesting is that you can reference this same object through a version of the `IComparer` interface that compares strings, like this:

```
IComparer<String> stringComparator = objectComparator;
```

At first glance, this statement seems to break every rule of type-safety that you can imagine. However, if you think about what the `IComparer<T>` interface does, this makes some sense. The purpose of the `Compare` method is to return a value based on a comparison between the parameters passed in. If you can compare `Objects`, you certainly should be able to compare `Strings`, which are just specialized types of `Objects`. After all, a `String` should be able to do anything that an `Object` can do—which is the purpose of inheritance.

This still sounds a little presumptive, however. How does the C# compiler know that you are not going to perform any type-specific operations in the code for the `Compare` method that might fail if you invoke the method through an interface based on a different type? If you revise the definition of the `IComparer` interface, you can see the `in` qualifier prior to the type parameter:

```
public interface IComparer<in T>
{
    int Compare(T x, T y);
}
```

The `in` keyword tells the C# compiler that either you can pass the type `T` as the parameter type to methods or you can pass any type that derives from `T`. You cannot use `T` as the return type from any methods. Essentially, this enables you to reference an object either through a generic interface based on the object type or through a generic interface based on a type that derives from the object type. Basically, if a type `A` exposes some operations, properties, or fields, then if type `B` derives from type `A` it must also expose the same operations (which might behave differently if they have been overridden), properties, and fields. Consequently, it should be safe to substitute an object of type `B` for an object of type `A`.

Covariance and contravariance might seem like fringe topics in the world of generics, but they are useful. For example, the `List<T>` generic collection class uses `IComparer<T>` objects to implement the `Sort` and `BinarySearch` methods. A `List<Object>` object can contain a collection of objects of any type, so the `Sort` and `BinarySearch` methods need to be able to sort objects of any type. Without using contravariance, the `Sort` and `BinarySearch` methods would need to include logic that determines the real types of the items being sorted or searched and then implement a type-specific sort or search mechanism. However, unless you are a mathematician it can be quite difficult to recall what covariance and contravariance actually do. The way I remember, based on the examples in this section, is as follows:

+   ■ Covariance If the methods in a generic interface can return strings, they can also return objects. (All strings are objects.)