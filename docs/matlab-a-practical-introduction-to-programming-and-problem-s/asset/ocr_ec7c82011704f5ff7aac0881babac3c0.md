```
>> disp(package.cost)
19.9900
```

However, when using fprintf only individual fields can be printed; the entire structure cannot be printed.

```
>> fprintf('%d \n', package.item_no, package.code)
123 g
```

The function rmfield removes a field from a structure. It returns a new structure with the field removed, but does not modify the original structure (unless the returned structure is assigned to that variable). For example, the following would remove the code field from the newpack structure, but store the resulting structure in the default variable ans. The value of newpack remains unchanged.

```
>> rmfield(newpack, 'code')
ans =
  item_no: 111
  cost: 19.9900
  price: 34.9500
```

```
>> newpack
newpack =
  item_no: 111
  cost: 19.9000
  price: 34.9500
  code: 'g'
```

To change the value of newpack, the structure that results from calling rmfield must be assigned to newpack.

```
>> newpack = rmfield(newpack, 'code')
newpack =
  item_no: 111
  cost: 19.9000
  price: 34.9500
```

# PRACTICE 8.2

A silicon wafer manufacturer stores, for every part in its inventory, a part number, quantity in the factory, and the cost for each.

onepart

| part_no | quantity | costper |
|---|---|---|
| 123 | 4 | 33 |

Create this structure variable using struct. Print the cost in the form $xx.xx.