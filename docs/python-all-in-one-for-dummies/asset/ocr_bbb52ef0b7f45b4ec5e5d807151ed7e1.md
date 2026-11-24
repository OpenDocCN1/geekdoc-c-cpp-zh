To call the function, you can pass a list inside the parentheses of the function, like this:

```
alphabetize(['Schreper', 'Maier', 'Santiago', 'Adams'])
```

As always, you can also pass in the name of a variable that contains the list, as in this example:

```
names = ['Schreper', 'Maier', 'Santiago', 'Adams']
alphabetize(names)
```

Either way, the function displays those names in alphabetical order:

```
Adams, Maier, Santiago, Schreper
```

Note that, if you just want the function to sort the original list, you don't need to bother with making a copy and all that. You can just sort the original list as shown in the following code:

```
def alphabetize(original_list=[]):
    """ Pass any list in square brackets. Function returns original list
    sorted. """
    original_list.sort()
```

In that example, the function returns the original list sorted, although if you run the function as is, you won't see any output, because there is no `print` statement inside the function to display anything on the screen. However, if you create a list, pass it to the function, and print the list, you'll see that the list is in alphabetical order, as in the following example:

```
fruits=['kiwi', 'pear', 'strawberry', 'plum', 'banana', 'artichoke']
alphabetize(fruits)
print(fruits)
```

The final `print()` statement displays the list in alphabetical order, as follows:

```
['artichoke', 'banana', 'kiwi', 'pear', 'plum', 'strawberry']
```

# Passing in an arbitrary number of arguments

A list provides one way of passing a lot of values into a function. You can also design the function so that it accepts any number of arguments. Note that this