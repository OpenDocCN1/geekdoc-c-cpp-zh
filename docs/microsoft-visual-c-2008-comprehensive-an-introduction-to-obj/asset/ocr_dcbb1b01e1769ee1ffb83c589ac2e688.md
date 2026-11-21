provides a guarantee that a class will contain specific methods. When a class implements the `IComparable<T>` interface, it must contain a `CompareTo()` method. The structures that correspond to the simple data types, such as `Int32` and `Double`, all implement this interface. For example, two integers, `x` and `y`, can be compared using the following expression:

```
x.CompareTo(y)
```

NOTE You first learned about the `CompareTo()` method in Chapter 2 and the `IComparable` interface in Chapter 7. You write your own interfaces in Chapter 8.

In this expression, `x` and `y` can use the `CompareTo()` method because they are implicitly promoted to their structure type (`Int32`), and that type implements the `IComparable<T>` interface. The `CompareTo()` method returns the following:

+   * 0 when `x` and `y` are equal
+   * A negative number when `x` is less than `y`
+   * A positive number when `x` is greater than `y`

When you create a class that implements `IComparable<T>`, you must declare a `CompareTo()` method that follows the same model. For example, Figure 20-18 contains a `Student` class that implements `IComparable`. This class differs from the earlier `Student` class (in Figure 20-4) in the shaded areas:

+   * The `IComparable` interface is listed in the class header. It indicates that a `Student` will be comparable to another `Student`.
+   * The `CompareTo()` method is implemented to return 0, 1, or -1 depending on whether the `Student` object used to invoke the method has an `IDNumber` equal to, greater than, or less than the `Student` that will be used as an argument to the `CompareTo()` method. Comparing `Student`s based on their ID numbers is the programmer’s choice; when you create a student class, you might decide `Student`s should be compared on the basis of their names, or some other field that `Student` objects contain. For the generic method to work, it does not matter how `Student`s are compared; it only matters that they are compared using a `CompareTo()` method that follows the usual format.