method is not particularly faster or better, so use whichever is easiest or makes the most sense. To pass in any number of arguments, use *args as the parameter name, like this:

```
def sorter(*args):
```

Whatever you pass in becomes a tuple named args inside the function. Remember, a tuple is an immutable list (a list you can't change). So if you want to change things, you need to copy the tuple to a list and then work on that copy. Here is an example where the code uses the simple statement newlist = list(args). You can read that as the variable named newlist is a list of all the things that are in the args tuple. The next line, newlist.sort(), sorts the list, and print displays the contents of the list:

```
def sorter(*args):
    """ Pass in any number of arguments separated by commas
    Inside the function, they treated as a tuple named args. """
    # Create a list from the passed-in tuple.
    newlist = list(args)
    # Sort and show the list.
    newlist.sort()
    print(newlist)
```

Figure 5-9 shows an example of running this code with a series of numbers as arguments in a Jupyter cell. As you can see, the resulting list is in sorted order, as expected.

![](bbox=[0.24, 0.57, 0.72, 0.75])

FIGURE 5-9: A function accepting any number of arguments with *args.

# Returning Values from Functions

So far, all most of our functions have displayed output on the screen so that you can make sure the function works. In real life, it’s more common for a function to return some value and put it in a variable specified in the calling code. The line