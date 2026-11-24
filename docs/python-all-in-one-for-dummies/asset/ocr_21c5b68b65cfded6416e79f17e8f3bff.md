In lieu of a built-in function, you can use a custom function that you define using def. For example, we can create a function named lowercaseof() that accepts a string and returns that string with all its letters converted to lowercase. Here is the function:

```
def lowercaseof(anystring):
    """ Converts string to all lowercase """
    return anystring.lower()
```

We made up the name lowercaseof, and anystring is a placeholder for whatever string you pass to it in the future. The line return anystring.lower() returns that string converted to all lowercase by using the .lower() method of the str (string) object.

![](bbox=[0.16, 0.33, 0.22, 0.39])

Suppose you write this function in a Jupyter cell or .py file. Then you call the function with something like print(lowercaseof('Zandsky')). What you get as output is the string converted to all lowercase, as in Figure 5-11.

```
: def lowercaseof(anystring):
    """ Converts string to all lowercase """
    return anystring.lower()
print(lowercaseof('Zandsky'))
zandsky
```

FIGURE 5-11: Putting a custom function named lowercaseof() to the test.

Okay, so now we have a custom function to convert any string to all-lowercase letters. How would we use that as a sort key? Easy. Use key=transform the same as before, but replace transform with your custom function name. Our function is named lowercaseof, so we'd use .sort(key=lowercaseof), as shown in the following:

```
def lowercaseof(anystring):
    """ Converts string to all lowercase """
    return anystring.lower()

names = [ 'Adams', 'Ma', 'diNeola', 'Zandsky' ]
names.sort(key=lowercaseof)
print(names)
```

Running this code to display the list of names puts them in the correct order, because it based the sort on strings that are all lowercase. The displayed names are the same as before because only the sorting, which took place behind the