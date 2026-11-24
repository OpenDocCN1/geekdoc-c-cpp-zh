Figure 4-13 shows an example in which we created the DWCO01 dictionary using the same keys as the product dictionary. After the dictionary is created, setdefault('taxable', True) adds a key named taxable and sets its value to True -- but only if that dictionary doesn't already have a key named taxable. It also adds a key named reorder_point and sets its value to 10, but again, only if that key doesn't already exist.

As you can see in the output from the code, after the fromkeys and setdefault operations, the new dictionary has all the same keys as the product dictionary plus a new key-value pair, reorder_point:10, which was added by the second setdefault. The taxable key in that output, though, is still None, because setdefault won't change the value of an existing key. It only adds a new key with the default value to a dictionary that doesn't already have that key.

```
>>> product = ...dictionary for product name product...
{'name': None,
 'unit_price': None,
 'quantity': 0,
 'in_stock': True,
 'models': None}
}
>>> # Create a dictionary for another SKU & DWCO01
DWCO01 = fromkeys(product.keys(), None)
DWCO01['name'] = 'Ultimate Widget'
DWCO01['unit_price'] = 34.99
DWCO01['quantity'] = 1
DWCO01.setdefault('reorder_point', 100)
DWCO01.setdefault('taxable', True)
>>> print(DWCO01)
{'name': 'Ultimate Widget', 'unit_price': 34.99,
 'quantity': 1, 'in_stock': True, 'models': None,
 'reorder_point': 100, 'taxable': True}
>>> print(DWCO01)
# Change the table field from None to True
print("taxable" after fromkeys() and setdefault())
print(DWCO01['taxable'])
# While the dictionary after changing table to true
print(DWCO01)
{'name': 'None', 'unit_price': None, 'taxable': None, 'in_stock': None, 'models': None, 'reorder_point': 100}
{'name': 'None', 'unit_price': None, 'taxable': True, 'in_stock': None, 'models': None, 'reorder_point': 100}
FIGURE 4-13: Experimenting with fromkeys and setdefault.
```

So what if you really did want to set the default of taxable to True, rather than none. The simple solution there would be to use the standard syntax, dictionaryname[key] = newvalue to change the value of the extant taxable key from None to True. The second output in Figure 4-13 proves that changing the value of the key in that manner did work.

# Nesting Dictionaries

By now it may have occurred to you that any given program you write may require several dictionaries, each with a unique name. But if you just define a bunch of dictionaries with names, how could you loop through the whole kit-and-caboodle