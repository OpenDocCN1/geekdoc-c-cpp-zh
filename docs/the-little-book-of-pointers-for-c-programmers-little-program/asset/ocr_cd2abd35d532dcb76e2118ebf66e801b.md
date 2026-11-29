This is the situation now:

![](bbox=[0.14, 0.11, 0.54, 0.33])

The `list.first` pointer is set to point to the new struct, temp:

```
```
list.first = temp;
```
```

So now `list.last` points to the previously-added element and `list.first` points to the newly-added element:

![](bbox=[0.14, 0.55, 0.54, 0.75])

The `temp->prev` pointer is set to point to list:

```
```
temp->prev = (LISTITEM*)&list;
```
```