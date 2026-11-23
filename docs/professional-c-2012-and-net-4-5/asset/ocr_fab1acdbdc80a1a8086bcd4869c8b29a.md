```
if (t1.Equals(t2))
    Console.WriteLine("the same content");
```

You can also create a custom IEqualityComparer, as shown in the following example, with the class TupleComparer. This class implements the two methods Equals() and GetHashCode() of the IEqualityComparer interface:

```
class TupleComparer : IEqualityComparer
{
    public new bool Equals(object x, object y)
    {
        return x.Equals(y);
    }

    public int GetHashCode(object obj)
    {
        return obj.GetHashCode();
    }
}
```

> NOTE Implementation of the Equals() method of the IEqualityComparer interface requires the new modifier or an implicit interface implementation because the base class Object defines a static Equals() method with two parameters as well.

The TupleComparer is used, passing a new instance to the Equals() method of the Tuple<T1, T2> class. The Equals() method of the Tuple class invokes the Equals() method of the TupleComparer for every item to be compared. Therefore, with the Tuple<T1, T2> class, the TupleComparer is invoked two times to check whether all items are equal:

```
if (t1.Equals(t2, new TupleComparer()))
    Console.WriteLine("equals using TupleComparer");
```

# SUMMARY

In this chapter, you've seen the C# notation to create and use simple, multidimensional, and jagged arrays. The Array class is used behind the scenes of C# arrays, enabling you to invoke properties and methods of this class with array variables.

You've seen how to sort elements in the array by using the IComparable and IComparer interfaces; and you've learned how to create and use enumerators, the interfaces IEnumerable and IEnumerator, and the yield statement.

Finally, you have seen how to unite objects of the same type to an array, and objects of different types to a tuple.

The next chapter focuses on operators and casts.