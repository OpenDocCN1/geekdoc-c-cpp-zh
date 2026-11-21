Do you see how this works? Let's work through it with a quick example:

```
class MyCloneable : public Cloneable { /*...*/ };
```

```
X<MyCloneable> x1;
```

X<T>'s impl_ has type:

```
XImpl<T, IsDerivedFrom<T, Cloneable>::Is>
```

In this case, T is MyCloneable, and so X<MyCloneable>'s impl_ has type:

```
XImpl<MyCloneable, IsDerivedFrom<MyCloneable, Cloneable>::Is>
```

which evaluates to

```
XImpl<MyCloneable, 1>
```

which uses the specialization of XImpl that makes use of the fact that MyCloneable is derived from Cloneable. But what if we instantiate X with some other type? Consider:

```
X<int> x2;
```

Now T is int, and so X<int>'s impl_ has type

```
XImpl<int, IsDerivedFrom<int, Cloneable>::Is>
```

which evaluates to

```
XImpl<int, 0>
```

which uses the unspecialized XImpl. Nifty, isn't it? It's not even hard to use, once written. From the user's point of view, the complexity is hidden inside X. From the point of view of X's author, it's just a matter of directly reusing the machinery already encapsulated in IsDerivedFrom, without needing to understand how the magic works.

Note that we're not proliferating template instantiations. Exactly one XImpl <T, ...> will ever be instantiated for any given T, either XImpl<T, 0> or XImpl<T, 1>. Although XImpl's second parameter could theoretically take any integer value, we've set things up here so that the integer can only ever be 0 or 1. (In that case, why not use a bool instead of an int? The answer is, for extensibility: It doesn't hurt to use an int, and doing so allows additional alternative implementations to be added easily in the future as needed—for example, if we later want to add support for another hierarchy that has a Cloneable-like base class with a different interface.)

# Requirements versus Traits

+   4. Is the approach in #3 the best way to require/detect the availability of a Clone()? Describe alternatives.

The approach in Question #3 is nifty, but I tend to like traits better in many cases—they're about as simple (except when they have to be specialized for every class in a hierarchy), and they're more extensible as shown in Items 30 and 31.