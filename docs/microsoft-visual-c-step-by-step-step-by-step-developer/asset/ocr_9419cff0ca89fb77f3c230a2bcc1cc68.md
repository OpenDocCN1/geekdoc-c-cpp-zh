```
if (this.Area() > circObj.Area())
    return 1;
    return -1;
}
}
```

If you examine the System.IComparable interface, you'll see that its parameter is defined as an object. However, this approach is not type safe. To understand why, consider what happens if you try to pass something that is not a Circle object to the CompareTo method. The System.IComparable interface requires the use of a cast to access the Area method. If the parameter is not a Circle but some other type of object, this cast will fail. However, the System namespace also defines the generic IComparable<T> interface, which contains the following method:

```
int CompareTo(T other);
```

Notice that this method takes a type parameter (T) rather than an object, and therefore it's much safer than the nongeneric version of the interface. The following code shows how you can implement this interface in the Circle class:

```
class Circle : System.IComparable<Circle>
{
    ... public int CompareTo(Circle other)
    {
        if (this.Area() == other.Area())
            return 0;
        if (this.Area() > other.Area())
            return 1;
        return -1;
    }
}
```

The parameter for the CompareTo method must match the type specified in the interface IComparable<Circle>. In general, it's preferable to implement the System.IComparable<T> interface rather than the System.IComparable interface. You can also implement both, and many types in .NET do.