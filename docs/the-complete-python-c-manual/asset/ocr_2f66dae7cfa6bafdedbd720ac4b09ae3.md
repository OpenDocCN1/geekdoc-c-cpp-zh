# # Splitting and Joining Strings

When dealing with data in Python, especially from a user's input, you will undoubtedly come across long sets of strings. A useful skill to learn in Python programming is being able to split those long strings for better readability.

# ## STRING THEORIES

You've already looked at some list functions, using .insert, .remove, and .pop but there are also functions that can be applied to strings.

**STEP 1** The main tool in the string function arsenal is .split(). With it you're able to split apart a string of data, based on the argument within the brackets. For example, here's a string with three items, each separated by a space:

```
text="Daniel Hannah Emma"
```

![](bbox=[0.05, 0.51, 0.48, 0.67])

**STEP 3** Note that the text.split part has the brackets, quotes, then a space followed by closing quotes and brackets. The space is the separator, indicating that each list item entry is separated by a space. Likewise, CSV (Comma Separated Value) content has a comma, so you'd use:

```
text="January, February, March, April, May, June"
months=text.split(",")
months
```

![](bbox=[0.5, 0.54, 0.95, 0.67])

**STEP 2** Now let's turn the string into a list and split the content accordingly:

```
names=text.split(" ")
```

Then enter the name of the new list, names, to see the three items.

![](bbox=[0.05, 0.77, 0.48, 0.94])

**STEP 4** You've previously seen how you can split a string into individual letters as a list, using a name:

```
name=list("David")
name
```

The returned value is 'D', 'a', 'v', 'i', 'd'. Whilst it may seem a little useless under ordinary circumstances, it could be handy for creating a spelling game for example.

![](bbox=[0.5, 0.81, 0.95, 0.94])