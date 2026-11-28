```
var list = new ArrayList(values);
list.Sort();

var genericlist = new List<int>(values);
genericlist.Sort();
```

The second one consistently performed better:

ArrayList: 0.1142 ms
List<T>: 0.0110 ms

To improve performance, the Common Language Runtime (CLR) creates a specialized type at run time when a generic type is first instantiated with a specific set of generic type arguments:

+   For value types, a new specialized type is created for each value type so that the values can be stored directly and there's no need for boxing to and unboxing from object. You can read more about this in chapter 13: 'What is boxing and unboxing?'.

+   For reference types, a single specialized type is created for all different reference types because the references are always of the same size and the actual instances are stored on the heap.

However, generics are not limited to classes. Other types can also be generic, as well as methods too.

LINQ (Language Integrated Query) uses Generics a lot. The following single line of code is strongly dependent on generics:

```
var numbers = new[] { 1, 2, 3 };
var asStrings = numbers.Select(number => number.ToString()); // { "1", "2", "3" }
```

The Select method is a generic method with two generic type parameters (TSource and TResult):

```
IEnumerable<TResult> Select<TSource, TResult>(this
IEnumerable<TSource> source, Func<TSource, TResult> selector);
```