```
case CompareType.LastName:
    return string.Compare(x.LastName, y.LastName);
case CompareType.Country:
    return string.Compare(x.Country, y.Country);
    if (result == 0)
        return string.Compare(x.LastName, y.LastName);
    else
        return result;
case CompareType.Wins:
    return x.Wins.CompareTo(y.Wins);
default:
    throw new ArgumentException("Invalid Compare Type");
}
}
```

> NOTE: The Compare method returns 0 if the two elements passed to it are equal with the order. If a value less than 0 is returned, the first argument is less than the second. With a value larger than 0, the first argument is greater than the second. Passing null with an argument, the method shouldn't throw NullReferenceException. Instead, null should take its place before any other element. -1 is returned if the first argument is null, and +1 if the second argument is null.

You can now use an instance of the RacerComparer class with the Sort method. Passing the enumeration RacerComparer.CompareType.Country sorts the collection by the property Country:

```
racers.Sort(new RacerComparer(RacerComparer.CompareType.Country));
```

Another way to do the sort is by using the overloaded Sort method, which requires a Comparison<T> delegate:

```
public void List<T>.Sort(Comparison<T>);
```

Comparison<T> is a delegate to a method that has two parameters of type T and a return type int. If the parameter values are equal, the method must return 0. If the first parameter is less than the second, a value less than zero must be returned; otherwise, a value greater than zero is returned:

```
public delegate int Comparison<T>(in T x, in T y);
```

Now you can pass a lambda expression to the Sort method to do a sort by the number of wins. The two parameters are of type Racer, and in the implementation the Wins properties are compared by using the int method CompareTo. Also in the implementation, r2 and r1 are used in reverse order, so the number of wins is sorted in descending order. After the method has been invoked, the complete racer list is sorted based on the racer's number of wins:

```
racers.Sort((r1, r2) => r2.Wins.CompareTo(r1.Wins));
```

You can also reverse the order of a complete collection by invoking the Reverse method.

# Read-Only Collections

After collections are created they are read/write, of course; otherwise, you couldn't fill them with any values. However, after the collection is filled, you can create a read-only collection. The List<T> collection has the method AsReadOnly that returns an object of type ReadOnlyCollection<T>. The class ReadOnlyCollection<T> implements the same interfaces as List<T>, but all methods and properties that change the collection throw a NotSupportedException. Beside the interfaces of List<T>, ReadOnlyCollection<T> also implements the interfaces IReadOnlyCollection<T> and IReadOnlyList<T>. With the members of these interfaces, the collection cannot be changed.