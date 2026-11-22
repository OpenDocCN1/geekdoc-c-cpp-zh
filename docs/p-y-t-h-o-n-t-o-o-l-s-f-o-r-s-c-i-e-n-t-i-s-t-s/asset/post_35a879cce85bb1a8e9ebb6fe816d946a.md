
In [151]: import sys # For system module.
In [152]: a_list = list(range(10000))
In [153]: a_tuple = tuple(a_list)
In [154]: a_set = set(a_list)
In [155]: sys.getsizeof(a_list)
Out[155]: 87616
In [156]: sys.getsizeof(a_tuple)
Out[156]: 80040
In [157]: sys.getsizeof(a_set)
Out[157]: 524504

A set of 10,000 elements takes up roughly six times the memory of a list and 6.5 times the memory of a tuple of the same size.

## Working with Sets

Table 9-4 lists some common methods for working with sets. You should substitute your own variable names for the ones shown in *italics*. In addition to these methods, you can use many of Python's built-in functions, such as `min()`, `max()`, and `len()`, with sets.

Table 9-4: Useful Built-in Set Methods

| Methods | Operator syntax | Description |
|---|---|---|
| `set1.add(item)` | | Add item to set |
| `set1.clear()` | | Reset set to empty |
| `set1.copy()` | | Returns a shallow copy of a set |
| `set1.difference(set2)` | `set1 - set2` | Return unshared items |
| `set1.difference_update(set2)` | `set1 -= set2` | Set set1 to items not in set2 |
| `set1.discard(item)` | | Removes selected item from a set |
| `set1.intersection(set2)` | `set1 & set2` | Return all items in both sets |
| `set1.intersection_update(set2)` | `set1 &= set2` | Set set1 to intersecting items |
| `set1.isdisjoint(set2)` | | Return True if no shared items |

### Table 9-4: Useful Built-in Set Methods (continued)

| Methods | Operator syntax | Description |
|---|---|---|
| `set1.issubset(set2)` | `set1 <= set2` | Return True if set2 contains set1 |
| `set1.issuperset(set2)` | `set1 >= set2` | Return True if set1 contains set2 |
| `set_name.pop()` | | Remove arbitrary element from a set |
| `set_name.remove(item)` | | Remove an item from a set |
| `set1.symmetric_difference(set2)` | `set1 ^ set2` | Return unshared set1 and set2 items |
| `set1.symmetric_difference_update(set2)` | `set1 ^= set2` | Set set1 to unshared items |
| `set1.union(set2)` | `set1 | set2` | Return all unique items in both |
| `set1.update(set2)` | `set1 |= set2` | Set set1 to unique set1 and set2 items |

The operator syntax column represents shorthand syntax that you can use with certain methods. These are obviously less readable than the full method names.

Sets are good choices for datasets that can't contain duplicates and that you need to compare to other datasets. Let's assume that you're studying the fauna in two farm ponds. We'll make the data set short for convenience, but imagine it's a much more extensive list (and uses proper taxonomical naming):

```
In [158]: pond1 = {'catfish', 'bullfrog', 'snail', 'planaria', 'turtle'}
In [159]: pond2 = {'bullfrog', 'crayfish', 'snail', 'leech', 'planaria'}
```

Next, add a gar to pond1:

```
In [160]: pond1.add('gar')
In [161]: pond1
Out[161]: {'bullfrog', 'catfish', 'gar', 'planaria', 'turtle', 'snail'}
```

If you try to add another gar to pond1, everything will appear to work, but you'll still have only one gar entry in the set because duplicates aren't permitted.

## Finding the Differences Between Two Sets

Let's assume that you've finished and have too many animals in each set to visually compare. That's okay; you can use the difference() method to look at animals that are unique to each pond. Figure 9-2 uses a Venn diagram to demonstrate what this method returns.

![](img/3b0a354c7b79ca72ad906e36596b24ff_276_0.png)

```
set1 = {-1, 0, 4, 5, 6}
set2 = {-5, 0, 4, 7, 8}
set1.difference(set2)
{-1, 5, 6}
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_276_1.png)

```
set1 = {-1, 0, 4, 5, 6}
set2 = {-5, 0, 4, 7, 8}
set2.difference(set1)
{-5, 7, 8}
```

Figure 9-2: The difference() set method

Applying this to our pond sets yields the following:

```
In [162]: pond1_unique_animals = pond1.difference(pond2)
In [163]: pond1_unique_animals
Out[163]: {'catfish', 'gar', 'turtle'}
In [164]: pond2_unique_animals = pond2.difference(pond1)
In [165]: pond2_unique_animals
Out[165]: {'crayfish', 'leech'}
```

Because there's no such thing as a pond without a turtle, these results suggest that you need to make another field trip to pond2.

## Finding the Duplicate Items in Two Sets

To see which animals are common to both ponds, use the intersection() method, described in Figure 9-3.

![](img/3b0a354c7b79ca72ad906e36596b24ff_276_2.png)

```
set1 = {-1, 0, 4, 5, 6}
set2 = {-5, 0, 4, 7, 8}
set1.intersection(set2)
{0, 4}
```

Figure 9-3: The intersection() set method

Using this method on our pond data yields the following:

```
In [166]: pond_common_animals = pond1.intersection(pond2)
```

```
In [167]: pond_common_animals
Out[167]: {'bullfrog', 'planaria', 'snail'}
```

You need to do this only for pond1 because you'll get the same result for pond2.intersection(pond1).

## Combining Sets

Now, suppose that you sample a large lake and find more animal species than in the small ponds:

```
In [168]: lake1 = {'bream', 'planaria', 'mussel', 'catfish', 'gar', 'snail', 'crayfish',
'turtle', 'bullfrog', 'cottonmouth', 'leech', 'alligator'}
```

You're curious if the lake environment behaves like a big pond that includes the same animals plus a few more. To determine this, you first must combine the pond animals into a single set using the union() method, as demonstrated in Figure 9-4.

![](img/3b0a354c7b79ca72ad906e36596b24ff_277_0.png)

```
set1 = {-1, 0, 4, 5, 6}
set2 = {-5, 0, 4, 7, 8}
set1.union(set2)
{-5, -1, 0, 4, 5, 6, 7, 8}
```

Figure 9-4: The union() set method

```
In [170]: pond_animals = pond1.union(pond2)
```

```
In [171]: print(pond_animals)
{'planaria', 'catfish', 'gar', 'snail', 'crayfish', 'turtle', 'bullfrog',
'leech'}
```

> NOTE
> You can combine multiple sets at once using this syntax: set1.union(set2, set3,
> set4...).

## Determining Whether One Set Is a Superset of Another

If the lake set contains all the animals in the pond_animals set, it's considered to be a superset. Figure 9-5 shows how supersets and subsets work.

![](img/3b0a354c7b79ca72ad906e36596b24ff_278_0.png)

```
set1 = {1, 2, 3, 4, 5}
set2 = {2, 3, 4}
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

## Creating Frozensets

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

## TEST YOUR KNOWLEDGE

- 11. Why shouldn't you use count() with a set?
- 12. To get all the elements in set1 and set2 but not in both, which of the following would you use?
  - a. set1.difference(set2)
  - b. set1.intersection(set2)
  - c. set1.symmetric_difference(set2)
  - d. set1.issubset(set2)
- 13. True or false: The best way to create an empty set is to use the set() function.
- 14. Which method will not work on a frozenset?
  - a. frozenset1.union(frozenset2)
  - b. len(frozenset1)
  - c. frozenset1.pop()
  - d. frozenset1.copy()

## Dictionaries

Short for dictionary, the `dict` data type is an ordered, iterable, mutable collection of values indexed by keys rather than numbers. The keys can be almost any data type and are mapped to one or more values. Dictionaries are considered the most important Python structure for storing and accessing data.

A dictionary looks different than tuples, lists, and sets, as it has key-value pairs. But like a set, it's surrounded by curly brackets:

```
{'a_key': 'a_value', 'another_key': 'another_value'}
```

Keys have the same properties as elements in a set: they must be unique and immutable because they get hashed. In fact, sets are just collections of dictionary keys with no corresponding values. And like sets, dictionaries take up more memory due to the use of a hashing process.

The dictionary key is like a word in a language dictionary and the values represent the definition(s) for that word. Keys can be multiple objects (like a word pair), as long as the multiple objects are immutable (tuples can be used but not lists).
