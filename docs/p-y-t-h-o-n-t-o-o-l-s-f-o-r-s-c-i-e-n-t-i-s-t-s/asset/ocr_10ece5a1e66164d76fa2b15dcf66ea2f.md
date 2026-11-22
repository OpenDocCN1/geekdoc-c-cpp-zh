| Method | Description | Example |
| :--- | :--- | :--- |
| clear() | Remove all dictionary elements | `dict_name.clear()` |
| copy() | Return a copy of a dictionary | `dict_name.copy()` |
| fromkeys() | Return a dictionary with the specified keys and a value | `dict_name = dict.fromkeys(key_tuple, value)` |
| get() | Return the value of a specified key | `dict_name.get(key)` |
| items() | Return a tuple of all key-value pairs | `dict_name.items()` |
| keys() | Return a list of a dictionary's keys | `dict_name.keys()` |
| pop() | Remove the element with the specified key | `dict_name.pop(key)` |
| popitem() | Remove the last inserted key-value pair | `dict_name.popitem()` |
| setdefault() | Insert specified key and value if no key, else return value if key exists | `dict_name.setdefault(key, value)` |
| update() | Update dictionary with specified key-value | `dict_name.update({key: value})` |
| values() | Return a list of the values in a dictionary | `dict_name.values()` |

Although you can change the value that's mapped to a key, there are no dictionary methods that let you add a value to an existing key. To do this, you'll need to import and use the collections third-party module. We'll look at collections and other helpful modules in Chapter 11.

# Getting the Contents of Dictionaries

The keys(), values(), and items() methods return the contents of dictionaries in list-like data types called dict_keys, dict_values, and dict_items(), respectively. You can iterate (loop) over these structures, but otherwise they don't behave like true lists. Here's how they work:

```
In [199]: chems = dict(HCl='acid', NaOH='base', HNO3='acid')

In [200]: chems.keys()
Out[200]: dict_keys(['HCl', 'NaOH', 'HNO3'])

In [201]: chems.values()
Out[201]: dict_values(['acid', 'base', 'acid'])

In [202]: chems.items()
Out[202]: dict_items([('HCl', 'acid'), ('NaOH', 'base'), ('HNO3', 'acid')])
```