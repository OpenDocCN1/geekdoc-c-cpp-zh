
| Method | What it Does |
| :--- | :--- |
| append() | Adds an item to the end of the list. |
| clear() | Removes all items from the list, leaving it empty. |
| copy() | Makes a copy of a list. |
| count() | Counts how many times an element appears in a list. |
| extend() | Appends the items from one list to the end of another list. |
| index() | Returns the index number (position) of an element within a list. |
| insert() | Inserts an item into the list at a specific position. |
| pop() | Removes an element from the list, and provides a copy of that item that you can store in a variable. |
| remove() | Removes one item from the list. |
| reverse() | Reverses the order of items in the list. |
| sort() | Sorts the list in ascending order. Put reverse=True inside the parentheses to sort in descending order. |

## What's a Tuple and Who Cares?

In addition to lists, Python supports a data structure known as a _tuple_. Some people pronounce that like two–pull. Some people pronounce it like _tuple_ (rhymes with _couple_). But it's not spelled _tuple_ or _couple_ so our best guess is that it's pronounced like _two-pull_. (Heck, for all we know, there may not even be a “correct” way to pronounce it. This probably doesn't stop people from arguing about the “correct” pronunciation at length, though.)

Anyway, despite the oddball name, a tuple is just an immutable list (like that tells you a lot). In other words, a tuple is a list, but after it's defined you can't change it. So why would you want to put immutable, unchangeable data in an app? Consider Amazon. If we could go into Amazon and change things at will, everything would cost a penny and we'd all have housefuls of Amazon stuff that cost a penny, rather than housefuls of Amazon stuff that cost more than a penny.

The syntax for creating a tuple is the same as the syntax for creating a list, except you don’t use square brackets. You have to use parentheses, like this:

```
prices = (29.95, 0.98, 4.95, 79.98, 2.95)
```

Most of the techniques and methods that you learned for using lists back in Table 3-1 don’t work with tuples because they are used to modify something in a list, and a tuple can’t be modified. However, you can get the length of a tuple using len(), like this:

```
print(len(prices))
```

You can use .count() to see how many time an item appears within the tuple. For example:

```
print(prices.count(4.95))
```

You can use in to see whether a value exists in a tuple, as in the following sample code:

```
print(4.95 in prices)
```

This returns True if the tuple contains 4.95. It returns False if it doesn’t contain that.

If an item exists within the tuple, you can get its index number. You’ll get an error, though, if the item doesn’t exist in the list. You can use in first to see whether the item exists before checking for its index number, and then you can return some nonsense value like –1 if it doesn’t exist, as in this code:

```
look_for = 12345
if look_for in prices:
    position = prices.index(look_for)
else:
    position=-1
print(position)
```

You can loop through the items in a tuple and display them in any format you want using format strings. For example, this code displays each item with a leading dollar sign and two digits for the pennies:

```
#loop through and display each item in the tuple.
for price in prices:
    print(f"${price:.2f}")
```

The output from running this code with the sample tuple is as follows:

```
$29.95
$9.98
$4.95
$79.98
$2.95
```

You cannot change the value of an item in a tuple using this kind of syntax:

```
prices[1] = 234.56
```

If you try that, you'll get an error message that reads TypeError: 'tuple' object does not support item assignment. This is telling you that you can't use the assignment operator, =, to change the value of an item in a tuple because a tuple is immutable, meaning its content cannot be changed.

Any of the methods that alter data, or even just copy data, from a list cause an error when you try them with a tuple. This includes .append(), .clear(), .copy(), .extend(), .insert(), .pop(), .remove(), .reverse(), and .sort(). In short, a tuple makes sense if you want to show data to users without giving them any means to change any of the information.

## Working with Sets

Python also offers sets as a means of organizing data. The difference between a set and a list is that the items in set have no specific order. Even though you may define the set with the items in a certain order, none of the items get index numbers to identify their positions.

To define a set, use curly braces where you would have used square brackets for a list and parentheses for a tuple. For example, here's a set with some numbers in it:

```
sample_set = {1.98, 99.9, 74.96, 2.5, .1, 16.3}
```

Sets are similar to lists and tuples in a few ways. You can use len() to determine how many items are in a set. Use in to determine whether an item is in a set. But you cannot get an item in a set based on its index number. Nor can you change an item that is already in the set.

You can't change the order of items in a set either. So you cannot use .sort() to sort the set or .reverse() to reverse its order.

You can add a single new item to a set using .add(), as in the following example:

```
sample_set.add((11,23))
```

You can also add multiple items to a set using .update(). But the items you're adding should also be defined as a list in square brackets, as in the following example:

```
sample_set.update([88, 123, 45, 2, 980])
```

You can copy a set. However, because the set has no defined order, when you display the copy, its items may not be in the same order as the original set, as shown in this code and its output:

```
# Define a set named sample_set.
sample_set = {1.90, 98.99, 74.05, 2.5, 1, 16.3}
# Show the whole set
print(sample_set)
# Make a copy and shoe the copy.
ss2 = sample_set.copy()
print(ss2)
{1.90, 98.99, 2.5, 1, 74.05, 16.3}
{16.3, 1.90, 98.99, 2.5, 1, 74.05}
```

You can loop through a set and display its contents formatted with f-strings. The last couple of code lines in Figure 3-12 show a loop that uses .5:.2f to format all the prices right-aligned within a width of six characters. The output from that code is shown at the bottom of the figure. You can see the output from the first few print statements. The list at the end is output from the loop that prints each value right-aligned.

Lists and tuples are two of the most commonly-used Python data structures. Sets don't seem to get as much play as the other two, but it's good to know about them. A fourth, and very widely-used Python data structure is the data dictionary, which you will learn about in the next chapter.

```
# Define a set named sample_set.
# Sets are unordered collections of unique elements.
# Show the whole set.
>>> print(sample_set)
{1, 98, 99, 0, 2.5, 1, 74.95, 16.3}
# Get the length of a set.
>>> len(sample_set)
8
True
# Add an item to a set.
>>> sample_set.add(102)
# Update a set with another set.
>>> sample_set.update([103, 104])
# Loop through the set and print each item right-aligned and formatted.
>>> for item in sample_set:
...     print('{:>5}'.format(item))
...
{1, 98, 99, 0, 2.5, 1, 74.95, 16.3, 102, 103, 104}
Set after add() and update():
{1, 98, 99, 0, 2.5, 1, 74.95, 16.3, 102, 103, 104}
Loop through set and print each item formatted.
98
99
0
1.00
2.50
16.30
74.95
11.25
102.00
103.00
104.00
```

### FIGURE 3-12: Playing about with Python sets.

## Chapter 4
Cruising Massive Data with Dictionaries

Data dictionaries, also called associative arrays in some languages, are kind of like lists, which we discuss in Chapter 3. But instead of each item in the list being identified by its position in the list, each item is uniquely identified by a key. You can define the key, which can be a string or a number, yourself. All that matters is that it be unique to each item in the dictionary.

To understand why uniqueness matters, think about phone numbers, email addresses, and Social Security numbers. If two or more people had the same phone number, then whenever someone called that number, all those people would get the call. If two or more people had the same email address, then all those people would get the same email messages. If two or more people had the same Social Security number, and one of those people was a million dollars behind in their taxes, you better hope you can convince the tax folks you’re not the one who owes a million dollars, even though your Social Security number is on the past–due bill.

The key in a dictionary represents one unique thing, and you can associate a value with that key. The value can be a number, string, list, tuple — just about anything, really. So you can think of a data dictionary as being kind of like a table where the first column contains a single item of information that’s unique to that item and the second column, the value, contains information that’s relevant to, and perhaps unique to, that key. In the example in Figure 4–1, the left column contains a key that’s unique to each row. The second column is the value assigned to each key.
