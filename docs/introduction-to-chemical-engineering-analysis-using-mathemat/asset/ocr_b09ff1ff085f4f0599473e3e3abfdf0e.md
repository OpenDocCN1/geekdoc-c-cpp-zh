Next, we can let g be specified and in this case we make it x^2:

```
g = x^2
```

```
Do[Print[g[i]], {i, 1, 4}]
```

```
g
x^2
x^2[1]
x^2[2]
x^2[3]
x^2[4]
x^2
```

Notice that because we specified g with the set equals sign, the output was x^2 of the index and not the square of the index. To obtain the square of the index, we write that explicitly into the Print statement:

```
g=. (* This clears g *)
```

```
Do[Print[i^2], {i, 1, 4}]
```

```
1
4
9
16
```

This is explicit, but it is not as powerful as having used the Table function to generate the squares. Let's see why:

```
b = Table[i^2, {i, 1, 4}]
```

```
{1, 4, 9, 16}
```

We see that the output from the Table function is not just the numbers, but it is an ordered list, enclosed in brackets. Furthermore, because we set it equal to b, we can immediately use that list for other purposes as it has been assigned to b. To do this, all we have to do is to call for b.