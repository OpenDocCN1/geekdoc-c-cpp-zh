# # Formatting Strings

When you work with data, creating lists, dictionaries and objects you may often want to print out the results. Merging strings with data is easy especially with Python 3, as earlier versions of Python tended to complicate matters.

# ## STRING FORMATTING

Since Python 3, string formatting has become a much neater process, using the .format function combined with curly brackets. It's a more logical and better formed approach than previous versions.

# ### STEP 1

The basic formatting in Python is to call each variable into the string using the curly brackets.

```
```
name="Conan"
print("The barbarian hero of the Hyborian Age is: {}".format(name))
```
```

![](bbox=[0.058, 0.44, 0.486, 0.64])

# ### STEP 3

You can of course also include integers into the mix:

```
```
number=10000
print("{} of {} was a skilled mercenary, and thief too. He once stole {} gold from a merchant.".format(name, place, number))
```
```

![](bbox=[0.508, 0.44, 0.936, 0.64])

# ### STEP 2

Remember to close the print function with two sets of brackets, as you've encased the variable in one, and the print function in another. You can include multiple cases of string formatting in a single print function:

```
```
name="Conan"
place="Cimmeria"
print("{} hailed from the North, in a cold land known as {}.".format(name, place))
```
```

![](bbox=[0.058, 0.75, 0.486, 0.94])

# ### STEP 4

There are many different ways to apply string formatting, some are quite simple, as we've shown you here; others can be significantly more complex. It all depends on what you want from your program. A good place to reference frequently regarding string formatting is the Python Docs webpage, found at www.docs.python.org/3/library/string.html. Here, you will find tons of help.

![](bbox=[0.508, 0.75, 0.936, 0.94])