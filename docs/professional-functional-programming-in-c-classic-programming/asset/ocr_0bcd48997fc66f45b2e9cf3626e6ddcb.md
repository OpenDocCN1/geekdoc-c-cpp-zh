which the colon seems to signify, but that wouldn't be correct because ListItem<string> itself is a valid type in this example. The generic type constraint T : X means that T may be equal to x, derived from X, or implementing X (if x is an interface). In other words, if you had an instance of type T called t, you would be able to assign a variable like this:

```
X x = t;
```

Constraints can mention specific types, like the preceding example, and in these cases the types can't be sealed. There are several special keywords that can be used instead of or in addition to a type specifier. The keyword class can specify that the type has to be a reference type, while struct denotes that it has to be a value type. In combination with class or with any specific type, the new() keyword (which must include the parentheses) can be used to require a default constructor on the type (that's a constructor without any parameters).

The final use of a constraint is to define a relationship between two type parameters. For instance, if there are parameters T and U, a constraint T : U would specify that T must be compatible with U (as described earlier).

Here are a few more examples of generic constraints, to demonstrate these slightly abstract explanations. Some of them demonstrate a few minor details of the syntax, such as the use of more than one where clause on a single generic type and more than one element in a where clause:

```
public class Factory<T> where T : new() {
  // ...
}

public class KeyedList<K, V>
  where K : IComparable
  where V : class {
  // ...

  public void Add(K key, V value) { .
}

  public void Add<KA, VA>(KeyedList<KA, VA> addList)
    where KA : K
    where VA : class, V {
    // adding the content of addList to this list
    // is now completely type safe
  }

  // ...
}
```

The last example is, admittedly, a rather complicated one of combining class level and method level type parameters with complex constraints. It is nevertheless entirely practical and a good summary of several of the features that have been discussed in this chapter.

When using constraints, there is one important consideration to keep in mind: the basic purpose of generics is to offer a type-safe way to write code that can easily work with different types. The more constraints are used, the more this idea is diluted, because flexibility is taken away by the