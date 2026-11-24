![](bbox=[0.28, 0.09, 0.9, 0.22])

# Figure 3 A Set is a Subset if it is Contained Entirely Within Another Set

The issubset method tests whether one set is a subset of another.

The issubset method returns True or False to report whether one set is a subset of another:

```
```python
canadian = { "Red", "White" }
british = { "Red", "Blue", "white" }
italian = { "Red", "white", "Green" }

if canadian.issubset(british) :
    print("All Canadian flag colors occur in the British flag.")
if not italian.issubset(british) :
    print("At least one of the colors in the Italian flag does not.")
```
```

You can also test for equality between two sets using the == and != operators. Two sets are equal if and only if they have exactly the same elements.

```
```python
french = { "Red", "White", "Blue" }
if british == french :
    print("The British and French flags use the same colors.")
```
```

# 8.1.4 Set Union, Intersection, and Difference

The union method produces a new set that contains the elements in both sets.

The union of two sets contains all of the elements from both sets, with duplicates removed (see Figure 4).

Use the union method to create the union of two sets in Python. For example:

```
```python
inEither = british.union(italian) # The set { "Blue", "Green", "White", "Red" }
```
```

Both the british and italian sets contain the colors Red and White, but the union is a set and therefore contains only one instance of each color.

Note that the union method returns a new set. It does not modify either of the sets in the call.

![](bbox=[0.35, 0.76, 0.8, 0.9])

The unique elements from both sets are included in the new set.

# Figure 4 The Union of Two Sets