upon which a class depends is the reflexive and transitive closure of the *directly depends on* relationship.

> > **VLADIMIR RESHETNIKOV** For the purposes of this rule, type arguments, if any, are ignored. For instance, although `A<C<T>>` and `A<C<T>>` are different types, the following declaration is still invalid:
> >
> > ```
> > class A<T> : A<A<T>> { }
> > ```
> >
> > Conversely, it is perfectly valid for a class to appear within a type argument for a constructed type specified as its base class:
> >
> > ```
> > class A<T> { }
> > class B : A<B[]> { } // Okay
> > ```

The example

```
```
class A: A { }
```
```

is erroneous because the class depends on itself. Likewise, the example

```
```
class B: A { }
class B: C { }
class C: A { }
```
```

is in error because the classes circularly depend on themselves. Finally, the example

```
```
class A: B.C { }
class B: A
{
    public class C { }
}
```
```

results in a compile-time error because A depends on B .C (its direct base class), which depends on B (its immediately enclosing class), which circularly depends on A.

Note that a class does not depend on the classes that are nested within it. In the example

```
```
class A
{
    class B: A { }
}
```
```

B depends on A (because A is both its direct base class and its immediately enclosing class), but A does not depend on B (because B is neither a base class nor an enclosing class of A). Thus the example is valid.

It is not possible to derive from a sealed class. In the example