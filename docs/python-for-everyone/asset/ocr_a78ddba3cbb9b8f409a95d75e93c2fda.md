# 6.3.1 Filling

This loop creates and fills a list with squares (0, 1, 4, 9, 16, ...). Note that the element with index 0 contains 0², the element with index 1 contains 1², and so on.

```
values = []
for i in range(n) :
    values.append(i * i)
```

# 6.3.2 Combining List Elements

If you want to compute the sum of a list of numbers, you can simply call the sum function. But suppose you have a list of strings and want to concatenate them. Then the sum method doesn't work. Fortunately, you have already seen in Section 4.5.1 how to compute the sum of a sequence of values, and that algorithm can be easily modified. Here is how to compute a sum of numbers:

```
result = 0.0
for element in values :
    result = result + element
```

To concatenate strings, you only need to change the initial value:

```
result = ""
for element in names :
    result = result + element
```

This simply concatenates the elements to one long string, such as "HarryEmilyBob". The next section shows you how to separate the elements.

# 6.3.3 Element Separators

> When separating elements, don't place a separator before the first element.

When you display the elements of a list, you usually want to separate them, often with commas or vertical lines, like this:

Harry, Emily, Bob

Note that there is one fewer separator than there are numbers. Add the separator before each element in the sequence except the initial one (with index 0), like this:

```
for i in range(len(names)) :
    if i > 0 :
        result = result + ", "
    result = result + names[i]
```

If you want to print values without adding them to a string, you need to adapt the algorithm slightly. Suppose we want to print a list of numbers like this:

32 | 54 | 67.5 | 29 | 35

The following loop achieves that:

```
for i in range(len(values)) :
    if i != 0 :
        print(" | ", end="")
    print(values[i], end="")
print()
```

Again, we skip the first separator.

![](bbox=[0.105, 0.735, 0.255, 0.835])

To print five elements, you need four separators.