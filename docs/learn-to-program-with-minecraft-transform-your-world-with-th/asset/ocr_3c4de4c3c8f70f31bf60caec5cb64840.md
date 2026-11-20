# # DICTIONARIES

Dictionaries are a type of list that uses a different approach. Instead of using an index to identify items, dictionaries identify items using a set of keys defined by the programmer.

For example, this raceTimes dictionary stores the names of people who ran in a race and their race times:

```
raceTimes = { 'Katy': 26,
 'Alex': 30,
 'Richard': 19 }
```

The key uniquely identifies each value in the dictionary. In this example, the key is the name of the person. The 'Katy' key has an associated value of 26.

Like lists, dictionaries are mutable; their content can be changed.

# ## DEFINING A DICTIONARY

To define a dictionary, use a pair of curly brackets around a set of key-value pairs. For example, you can use a dictionary to describe a person. You can use keys like 'name' and 'favoriteAnimal' to store information about the person, like so:

```
person = { 'name': 'David',
 'age': 42,
 'favoriteAnimal': 'Snake',
 'favoritePlace': 'Inside a cardboard box' }
```

In this example, every key is a string. Each key is paired with a value using a colon. For example, 'age' is a key and 42 is its corresponding value. Items in the dictionary are then separated by commas.

You may have noticed that using dictionaries makes it easy for a programmer to understand what each item in the list represents; for example, it's easy to understand that the 'name' key stores a name, not a number or some other random information.

You can also use integers and floats as dictionary keys. Using floats or integers in dictionaries is very useful when the keys you want to match with values don't follow a strict sequence.

The following example creates a dictionary of train times. The train time (which is a float) is stored as the key, and the destination of the train is stored as the value:

```
trainTimes = { 1.00: 'Castle Town',
 2.30: 'Sheep Farm',
 3.15: 'Lake City', }
```