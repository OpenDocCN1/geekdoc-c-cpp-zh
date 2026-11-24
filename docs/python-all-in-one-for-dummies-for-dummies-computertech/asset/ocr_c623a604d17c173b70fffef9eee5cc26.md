You would, of course, see Henry Jackson, the name (value) that goes with the key 'hr jackson'.

How about if you ran this bit of code?

```
person = 'schmeedledorp'
print(people[person])
```

Figure 4-6 shows what would happen. You get an error because nothing in the people dictionary has the key value 'schmeedledorp'.

![](bbox=[0.1, 0.29, 0.8, 0.6])

# Getting the length of a dictionary

The number of items in a dictionary is considered its length. As with lists, you can use the len() statement to determine a dictionary’s length. The syntax is:

```
len(dictionaryname)
```

As always, replace dictionaryname with the name of the dictionary you’re checking. For example, the following code creates a dictionary, then stores its length in a variable named howmany:

```
people = {
    'htanaka': 'Haru Tanaka',
    'ppatel': 'Priya Patel',
    'bgarcia': 'Benjamin Alberto Garcia'
}
```