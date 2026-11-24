![](bbox=[0.12, 0.08, 0.55, 0.42])

# FIGURE 13.7 Inserting an Item into a Sorted List

```
Set index = length - 1
WHILE index >= 0 AND item < data[index]
    Set data[index + 1] = data[index]
    Decrement index
Set data[index + 1] = item
Increment length
```

![](bbox=[0.15, 0.61, 0.85, 0.84])

Notice that this algorithm works even if the list is empty. When the list is