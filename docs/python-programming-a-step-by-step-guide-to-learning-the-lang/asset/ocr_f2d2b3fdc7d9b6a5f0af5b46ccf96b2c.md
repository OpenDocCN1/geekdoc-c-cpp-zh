# 5.5.4 Removing or Deleting Elements of a Dictionary

In Python, you can remove or delete elements from a dictionary using the following methods:

+   1. The del keyword: You can use the del keyword to remove a specific key-value pair from a dictionary. For example:

```
del my_dict["name"]
print(my_dict) # Output: {"age": 25, "gender": "male"}
```

This will remove the key-value pair with the key "name" from the dictionary. "my_dict".

+   2. The pop() method: The pop() method removes a specific key-value pair from a dictionary and returns its value. If the key is not found in the dictionary, it raises a KeyError exception. For example:

```
value = my_dict.pop("age")
print(value) # Output: 25
print(my_dict) # Output: {"gender": "male"}
```

+   4. The popitem() method: The popitem() method removes and returns an arbitrary key-value pair from a dictionary. If the dictionary is empty, it raises a KeyError exception. For example:

```
item = my_dict.popitem()
print(item) # Output: ("gender", "male")
print(my_dict) # Output: {}
```

+   5. The clear() method: The clear() method removes all key-value pairs from a dictionary. For example:

```
my_dict.clear()
print(my_dict) # Output: {}
```

# 5.5.5 Python Dictionary Methods

Python's built-in dictionary data type provides several methods that can be used to manipulate dictionaries. Here are some of the most commonly used dictionary methods:

| Method | Description |
| :--- | :--- |
| dict.clear() | Removes all items from the dictionary. |
| dict.copy() | Returns a shallow copy of the dictionary. |