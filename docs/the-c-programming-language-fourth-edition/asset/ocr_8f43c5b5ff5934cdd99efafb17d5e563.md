```
template<typename T>
void f(T a)
{
static_assert(Is_array<T>(), "f(): not an array");
constexpr int dn {Extent<a,2>()};
// the number of elements in the 2nd dimension (zero based)
// ..
}
ptg10564057
```

Here, I again used constexpr versions of the type functions returning numeric values (§28.2.2).

The type relations are predicated on two types:

# Type Relations (§iso.20.9.6)

```
is_same<X,Y>
```

Is X the same type as Y?

```
is_base_of<X,Y>
```

Is X a base of Y?

```
is_convertible<X,Y>
```

Can an X be implicitly converted to a Y?

For example:

```
template<typename T>
```