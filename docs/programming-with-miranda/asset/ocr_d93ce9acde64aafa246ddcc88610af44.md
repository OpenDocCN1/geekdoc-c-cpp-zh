+   1. The empty list [] which must always be considered because it is either a terminating value or an illegal option.
+   2. The general list (front : rest) which also must always be considered; the function body corresponding to this pattern is where the recursive application is normally found.
+   3. Specific “n item” lists. For example the single item list (item : []), since there is a class of functions (for example listmax in Exercise 3.6) that require at least one element in the list for a meaningful result.

# List reversal

This section explores the design of the function myreverse, which reverses the order of the items in a list (and therefore has the type [*] -> [*]).5 The discussion also highlights some important properties of list manipulation using : and ++.

The function definition can be derived by case analysis of possible input values:

+   1. The empty list.
+   2. A list of one item.
+   3. A list of two items, which is the simplest case where the list is transformed.
+   4. A general list.

List reversal for the first two cases is trivial:

```
myreverse [] = []
myreverse [item] = [item]
```

Considering the third case, the desired result can be seen as simply reversing the two elements of the list. This means that the list must be deconstructed to give a name to each of the two elements and then reconstructed with the elements reversed.

The deconstruction of the list can be done using pattern matching with either the aggregate format or the constructed format for the list:

```
myreverse1 [front, final] = ???
myreverse2 (front : rest) = ???
```

Remember that final and rest are not the same thing—the former refers to an item, whereas the latter refers to a list (which contains both the final item and the empty list).

Similarly, there are three ways to reconstruct the list—using either the : operator or using the list aggregate format or using the ++ operator. Here are the six possibilities:

5 Note that the Miranda Standard Environment also provides a function called reverse which has the same functionality.