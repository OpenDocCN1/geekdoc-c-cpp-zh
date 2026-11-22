# Determining Whether One Set Is a Superset of Another

If the lake set contains all the animals in the pond_animals set, it's considered to be a superset. Figure 9-5 shows how supersets and subsets work.

![](bbox=[0.24, 0.14, 0.4, 0.24])

```
set1 = (1, 2, 3, 4, 5)
set2 = (2, 3, 4)
set1.issuperset(set2)
True
set2.issubset(set1)
True
```

Figure 9-5: The `issuperset()` and `issubset()` set methods

If you run `issuperset()` on the lake set, it will return True, indicating that all of the pond animals are present in the lake:

```
In [172]: lake1.issuperset(pond_animals)
Out[172]: True
```

# Creating Frozensets

The built-in `frozenset()` function takes an iterable object as input and makes it immutable. The resulting “frozenset” is a set with elements that can't be added, removed, or altered.

Frozensets are mainly used as dictionary keys (which must be immutable) or as elements in other sets, because sets can't be inserted into sets. Frozensets are “safer” than sets, as there's no risk of accidentally changing elements in frozensets later in your code.

To make a frozenset, pass the function an iterable, such as another set:

```
In [173]: a_set = {1, 2, 3}

In [174]: a_frozenset = frozenset(a_set)

In [175]: a_frozenset
Out[175]: frozenset({1, 2, 3})
```

You can use the same functions and methods on frozensets that you use on sets, as long as they don't change the frozenset. Mathematical set operations such as intersection, difference, and union will all work on frozensets.