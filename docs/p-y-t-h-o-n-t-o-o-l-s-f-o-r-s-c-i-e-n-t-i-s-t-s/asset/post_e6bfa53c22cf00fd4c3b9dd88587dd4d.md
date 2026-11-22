
They're the same object. So, if you alter one, you alter the other:

```
In [113]: my_patroni[0] = 'stag'
```

```
In [114]: my_patroni
Out[114]: ['stag', 'hare', 'doe']

In [115]: your_patroni
Out[115]: ['stag', 'hare', 'doe']
```

Changing the first item in my_patroni changed the same item in your_patroni. This kind of behavior can keep you up bug-hunting all night.

To properly copy a mutable object, like a list, use the copy() method:

```
In [116]: my_patroni = ['cat', 'hare', 'doe']
```

```
In [117]: your_patroni = my_patroni.copy()
```

```
In [118]: your_patroni
Out[118]: ['cat', 'hare', 'doe']
```

Alternatively, you can use slice notation to copy the whole list from start to finish:

```
In [119]: your_patroni = my_patroni[:]
```

Regardless of the method, each list object has a separate identity:

```
In [120]: id(my_patroni), id(your_patroni)
Out[120]: (281240443968, 281240620288)
```

That's great, but we're not through yet. The slice and copy() methods make a _shallow copy_. This means that if a list contains nested lists, copy() duplicates only references to the inner, nested lists. Let's look at an example:

```
In [121]: my_patroni = [['cat', 'hare'], ['doe', 'stag']]
```

```
In [122]: your_patroni = my_patroni.copy()
```

```
In [123]: id(my_patroni), id(your_patroni)
Out[123]: (281240513024, 281240710976)
```

As expected, these two lists have different identities, meaning that they're different objects. Now let's check the identity of the first nested list, at index 0:

```
In [124]: id(my_patroni[0]), id(your_patroni[0])
Out[124]: (281240520640, 281240520640)
```

This inner list is the same object in both lists. To prove it, change the first item in this list to wolf. Remember, the first index references the first nested list, and the second index references the first item in this list.

```
In [125]: my_patroni[0][0] = 'wolf'
```

```
In [126]: my_patroni
Out[126]: [['wolf', 'hare'], ['doe', 'stag']]
```

```
In [127]: your_patroni
Out[127]: [['wolf', 'hare'], ['doe', 'stag']]
```

Again, changing an item in one list has changed the same item in another. Note that this behavior extends only to the nested lists. If you append a new item to the my_patroni list, it won't affect your_patroni:

```
In [128]: my_patroni.append('Manx cat')
```

```
In [129]: my_patroni
Out[129]: [['wolf', 'hare'], ['doe', 'stag'], 'Manx cat']
```

```
In [130]: your_patroni
Out[130]: [['wolf', 'hare'], ['doe', 'stag']]
```

To avoid this type of behavior, you should import the built-in copy module and use its deepcopy() method:

```
In [131]: import copy
```

```
In [132]: their_patroni = copy.deepcopy(your_patroni)
```

```
In [133]: their_patroni
Out[133]: [['wolf', 'hare'], ['doe', 'stag']]
```

```
In [134]: id(your_patroni[0]), id(their_patroni[0])
Out[134]: (281240520640, 2818240188368)
```

Now, the nested lists are separate objects, and you've created a true copy of the original. No more “quantum entanglement” with “spooky action at a distance.”

For a slight slowdown in your code, deepcopy() will ensure that you're copying any internal object references. This includes all mutable objects within a list at every possible level, thereby avoiding bugs that can cost you much more time to find and correct.

## Checking for Membership

You can check whether an item occurs in a list using the `in` and `not in` keywords. These also work on other container data types, as shown here:

```
In [135]: my_patroni = ['cat', 'hare', 'doe']
```

```
In [136]: 'hare' in my_patroni
Out[137]: True

In [138]: 'wolf' in my_patroni
Out[138]: False
```

Doing this for large lists is not recommended, however. Checking for membership in a list is computationally expensive and thus slow. Python must check through every value in a list to perform this operation, whereas in other collection data types such as sets and dictionaries, it can use very fast hash tables for a noticeable improvement in performance. It's easy to convert a list to a set for this purpose, and we'll do it later in this chapter.

## TEST YOUR KNOWLEDGE

- 6. Create an empty list named patroni and then add a tiger, shark, and weasel to it all at once.
- 7. Delete all of the items in the previous patroni list.
- 8. Which is the wrong way to add "shrew" to the patroni list?
  - a. patroni.append("shrew")
  - b. patroni += ["shrew"]
  - c. patroni = patroni + "shrew"
  - d. patroni = patroni + ["shrew"]
- 9. Why shouldn't you use patroni += 'shrew'?
  - a. You'll raise TypeError: can only concatenate list (not "str") to list
  - b. Augmented operators work only with strings and mathematical expressions
  - c. Each letter in "shrew" will become a separate item in the list
  - d. No one uses a shrew as a patronus
- 10. J.K. Rowling's personal patronus is a:
  - a. Manx cat
  - b. Jack Russell terrier
  - c. Heron
  - d. Hummingbird

A set is a mutable, unordered, iterable collection of *unique* elements (no duplicates allowed). Sets are designed to work like their mathematical counterparts and thus support operations such as union, intersection, and difference. Sets look like tuples and lists except that they're enclosed in curly brackets.

```
{'K. L. Putney', 'M. B. Clark', 'S. B. Vaughan'}
```

Sets are based on a data structure known as a *hash table* that makes adding and searching for elements in them very fast (we looked at this data structure back in “The Debugger Pane” on page 90). A deep discussion of hash tables is beyond the scope of this book, but basically, hashing is a process whereby a key or string of characters is transformed into a shorter, fixed-length value that’s easier to find, and these values are stored in a hash table for easy look-up.

Besides being significantly faster than tuples and lists for membership tests, sets let you efficiently remove duplicate values from those data types by converting them into a set. On the other hand, sets are slightly slower during iteration and take up more memory. And because sets are unordered, you can’t access elements using indexes, as you can with the tuples and lists.

## Creating Sets

Sets consist of a sequence of comma-separated values enclosed by curly brackets ({):

```
In [139]: a_set = {1, 2, 3}
```

```
In [140]: a_set
Out[140]: {1, 2, 3}
```

You can also copy sets using the built-in set() function:

```
In [141]: new_set = set(a_set)
```

```
In [142]: new_set
Out[142]: {1, 2, 3}
```

The set() function also converts other data types to sets:

```
In [143]: a_string = 'Hello, World!'
```

```
In [144]: a_set = set(a_string)
```

```
In [145]: a_set
Out[145]: {' ', '!', ',', 'H', 'W', 'd', 'e', 'l', 'o', 'r'}
```

This snippet turned the string a_string into a set. Note that each character in the string is now a separate element in the set, duplicates have been removed, and the elements are unordered.

As a side note, to create an empty set you must use set(), not {}, as the latter creates an empty dictionary, a data structure that we'll cover in the next section.

Because “set” is the name of a function, you should never use it as a variable name.

The elements in sets must be hashable, which means they must be immutable. Because Python hashes each element in a set and stores the hash value, if you change an element in place, it gets hashed again, and the new hash value is stored in a different location in the hash table. This can cause conflicts and lost elements that prevent the set from working correctly.

Integers, floats, and strings are immutable, as are tuples composed of immutable items. You can check whether an object in Python is hashable using the hash() function:

```
In [146]: hash('astroLab')
Out[146]: -4570350835965251752
```

Because the string 'astroLab' is immutable, it was assigned a hash value. If you try this with a mutable list, however, you'll raise a TypeError.

To use a mutable sequence in a set, you first must convert it to a tuple. In this example, we convert a list to a tuple while assigning it to a set:

```
In [147]: my_set = {tuple(['a', 'list'])}
In [148]: my_set
Out[148]: ({'a', 'list'})
```

This works only if the tuple doesn't contain mutable items, such as a list:

```
In [149]: a_tuple = (1, 2, 3, ["Hello, World!"])
In [150]: my_set = set(a_tuple)
Traceback (most recent call last):

File "C:\\Users\\hanna\\AppData\\Local\\Temp\\ipykernel_3856/1713377465.py", line 1, in <module>
my_set = set(a_tuple)

TypeError: unhashable type: 'list'
```

If you have lists in your tuple, you'll need to convert them into tuples, as well.

Because sets use hash tables, they take up more memory than tuples and lists. Enter the following code into the console to see the difference:
