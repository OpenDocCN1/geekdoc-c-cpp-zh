
## 5.4.5 Python Set Methods

In Python, sets are built-in data structures that are used to store unique elements. Sets are mutable and unordered, and they are defined using curly braces { } or the built-in set() function. Here are some common methods that can be used with sets in Python:

- add(element): Adds an element to the set.
- clear(): Removes all elements from the set.
- copy(): Returns a shallow copy of the set.
- difference(set): Returns a set containing the elements that are only in the original set and not in the specified set.
- difference_update(set): Removes the elements that are in the specified set from the original set.
- discard(element): Removes an element from the set if it is present.
- intersection(set): Returns a set containing the elements that are common to both the original set and the specified set.
- intersection_update(set): Removes the elements that are not in the specified set from the original set.
- isdisjoint(set): Returns True if the set has no elements in common with the specified set.
- issubset(set): Returns True if all elements of the set are in the specified set.
- issuperset(set): Returns True if all elements of the specified set are in the original set.
- pop(): Removes and returns an arbitrary element from the set. If the set is empty, it raises a KeyError.
- remove(element): Removes an element from the set. If the element is not in the set, it raises a KeyError.
- symmetric_difference(set): Returns a set containing the elements that are in either the original set or the specified set, but not in both.
- symmetric_difference_update(set): Inserts the elements from the specified set that are not already in the original set, and removes the elements from the original set that are in the specified set.
- union(set): Returns a set containing all elements from the original set and the specified set.
- update(set): Adds the elements from the specified set to the original set.

Additionally, there are some other in-built methods available like len(), min(), max() etc.

You can use these methods to perform various operations on sets in Python. It's also worth noting that python set has also support of set comprehension, which allows you to create a new set using a single line of code.

## 5.4.6 The in Operator

In Python, the in operator is used to check if an element is present in a sequence, such as a list, tuple, set, or string. The in operator returns a Boolean value indicating whether the element is found in the sequence. For example, if you have a list of numbers called numbers and you want to check if the number 5 is in the list, you can use the in operator like shown in below.

```
numbers = [1, 2, 3, 4, 5]
if 5 in numbers:
    print("5 is in the list.")
```

## 5.4.7 Python Set Functions

In Python, the built-in set functions are used to perform various operations on sets, such as checking if all elements meet a certain condition, finding the number of elements in a set, or finding the maximum or minimum element in a set. These functions can be used on any iterable, which includes lists, tuples, and sets. Here are some examples of how you can use the built-in set functions in a Python program:

```
# using the all() function
numbers = {1, 2, 3, 4, 5}
if all(x > 0 for x in numbers):
    print("All numbers in the set are positive.")

# using the any() function
numbers = {1, 2, 3, 4, 5}
if any(x > 4 for x in numbers):
    print("There are numbers greater than 4 in the set.")
```

```
# using the len() function
numbers = {1, 2, 3, 4, 5}
print("The set has", len(numbers), "elements.")

# using the max() function
numbers = {1, 2, 3, 4, 5}
print("The largest element in the set is", max(numbers))

# using the min() function
numbers = {1, 2, 3, 4, 5}
print("The smallest element in the set is", min(numbers))
```

## 5.4.8 Frozen Sets

In Python, a frozen set is a built-in immutable set data type. This means that once a frozen set is created, its elements cannot be added, removed or modified. Frozen sets are defined using the frozenset() built-in function or by using curly braces with a 'f' prefix. A frozen set can be useful in situations where you want to use a set as a key in a dictionary or as an element in another set, but you don't want the set to be modified. Here's an example of how to create a frozen set:

```
# Creating a frozen set using the frozenset() function
fruits = frozenset(["apple", "banana", "cherry"])
print(fruits) # output: frozenset({'apple', 'banana', 'cherry'})

# Creating a frozen set using a set literal
fruits = f{'apple', 'banana', 'cherry'}
print(fruits) # output: frozenset({'apple', 'banana', 'cherry'})
```

As you can see, the output of the print statement is a frozenset object. You can use the same set methods, such as union() and intersection() on frozen sets and also use the built-in set functions such as len(), min() and max() etc. Because frozen sets are immutable, you can't add or remove elements from them after they've been created, and you can't modify their elements either.

```
fruits.add("orange") # raises an error
fruits.remove("banana") # raises an error
fruits.clear() # raises an error
```

Frozen sets are useful in situations where you need a set that can be used as a key in a dictionary, or as an element in another set, but you don't want the set to be modified.

## 5.5 Python Dictionary

In Python, a dictionary is a built-in data structure that stores key-value pairs, where each key is unique. Dictionaries are mutable, which means that you can add, remove, or modify elements after the dictionary has been created.

### 5.5.1 Creating a Dictionary

Dictionaries are defined using curly braces {} or the built-in dict() function. Here's an example of how to create a dictionary:

```
# Creating a dictionary using curly braces
person = {"name": "John", "age": 30, "city": "New York"}

# Creating a dictionary using the dict() function
person = dict(name="John", age=30, city="New York")
```

In this example, the dictionary "person" contains three key-value pairs: "name" is the key and "John" is the value, "age" is the key and 30 is the value, and "city" is the key and "New York" is the value.

### 5.5.2 Accessing a Dictionary

In Python, a dictionary is a collection of key-value pairs, where each key is unique. To access a value in a dictionary, you can use the key in square brackets [] after the dictionary variable name. For example, if you have a dictionary called "my_dict" with a key "name" and a value "John", you can access the value like this:

```
my_value = my_dict["name"]
print(my_value) # Output: "John"
```

You can also use the get() method to access a value. This method takes a key as an argument and returns the value for that key if it exists in the dictionary, otherwise it returns None (or a default value if specified). For example:

```
my_value = my_dict.get("name")
print(my_value) # Output: "John"
```

If you want to check if a key is present in the dictionary or not, you can use the in keyword. For example:

```
if "name" in my_dict:
    print("name key found")
else:
    print("name key not found")
```

It will return "name key found"

### 5.5.3 Updating a Dictionary

In Python, you can update the values of a dictionary by using the key in square brackets [] after the dictionary variable name, and assigning a new value to it. For example, if you have a dictionary called "my_dict" with a key "name" and a value "John", you can update the value like this:

```
my_dict["name"] = "Bob"
print(my_dict) # Output: {"name": "Bob"}
```

You can also use the update() method to update multiple key-value pairs in a dictionary at once. This method takes another dictionary as an argument and adds its key-value pairs to the original dictionary. For example:

```
new_dict = {"age": 25, "gender": "male"}
my_dict.update(new_dict)
print(my_dict) # Output: {"name": "Bob", "age": 25, "gender": "male"}
```

```
my_dict["address"] = "NYC"
print(my_dict) # Output: {"name": "Bob", "age": 25, "gender": "male", "address": "NYC"}
```

It will add the key "address" to the dictionary with value "NYC"
