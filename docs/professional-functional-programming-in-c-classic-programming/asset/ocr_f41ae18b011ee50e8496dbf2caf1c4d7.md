Nice and elegant, it demonstrates the simplicity of the algorithm. Of course there's the usual problem with recursion when lists get long; you may see a stack overflow. For that reason, here's another implementation that doesn't look as nice, but doesn't use recursion:

```
public static List<T> Append(List<T> one, List<T> other) {
    if (one.IsEmpty)
        return other;
    List<T> newList = other;
    foreach (var element in one.Reverse())
        newList = newList.Cons(element);
    return newList;
}
```

Removing items is much more complicated. You have to move all the items aside that come before the one you want to remove, then drop that item itself, and prepend those items you moved aside. Figure 16-2 illustrates the necessary steps:

+   1. At this point the application has an outer scope reference to a list with five elements, while a separate unit of work is running with a reference to only three of those elements.
+   
+   2. From the perspective of the outer scope, the element “3” has been removed. This has resulted in modified clones of “4” and “5” being created, which skip the “3” item, effectively removing it from that point of view. At the same time, the separate unit of work can still see the “3” just before.

![](bbox=[0.1, 0.55, 0.6, 0.83])

FIGURE 16-2: Persistent list remove

Here's the implementation:

```
public static List<T> Remove(List<T> list, T element) {
    var memory = List<T>.Empty;
    var temp = list;
    while (!temp.IsEmpty &&
```