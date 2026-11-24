
# Otherwise, print it and keep going for a while.
print(number)
# Increment the loop counter.
counter += 1
print('Loop is done')

The first time you run that app, your output may look something like Figure 2-14. The second time, you may get something like Figure 2-15. There's just no way to predict the result because the random number is indeed random and not predictable (which is an important concept in many games).

```
import random
print("Numbers that aren't evenly divisible by 5")
counter = 0
while counter < 10:
    # Get a random number.
    number = random.randint(1, 999)
    if number % 5 == 0:
        # If it's evenly divisible by 5, bail out.
        break
    # Otherwise, print it and keep going for a while.
    print(number)
    # Increment the loop counter.
    counter += 1
print('Loop is done')

Numbers that aren't evenly divisible by 5
729
317
753
337
366
981
543
207
Loop is done
```

FIGURE 2-14: A while loop with break.

```
import random
print("Numbers that aren't evenly divisible by 5")
counter = 0
while counter < 10:
    # Get a random number.
    number = random.randint(1, 999)
    if number % 5 == 0:
        # If it's evenly divisible by 5, bail out.
        break
    # Otherwise, print it and keep going for a while.
    print(number)
    # Increment the loop counter.
    counter += 1
print('Loop is done')

Numbers that aren't evenly divisible by 5
437
377
197
Loop is done
```

FIGURE 2-15: The same code as in Figure 2-14 on a second run.

## Chapter 3

## Speeding Along with Lists and Tuples

Sometimes in code you work with one item of data at a time, such as a person's name or a unit price or a username. Other times, you work with larger sets of data, such as a list of people's names or a list of products and their prices. These sets of data are often referred to as lists or arrays in most programming languages.

Python has lots of easy, fast, and efficient ways to deal with all kinds of data collections, as you discover in this chapter. As always, we encourage you to follow along in a Jupyter notebook or .py file. The “doing” part helps with the “understanding” part.

### Defining and Using Lists

The simplest data collection in Python is a list. We provided examples of these in the preceding chapter. A list is any list of data items, separated by commas, inside square brackets. Typically, you assign a name to the list using an = character, just as you would with variables. If the list contains numbers, don't use quotation marks around them. For example, here is a list of test scores:

```
scores = [85, 92, 78, 90, 98, 84]
```

If the list contains strings, those strings should, as always, be enclosed in single or double quotation marks, as in this example:

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
```

To display the contents of a list on the screen, you can print it just as you would print any regular variable. For example, executing print(students) in your code after defining that list displays the following on the screen:

```
['Mark', 'Amber', 'Todd', 'Anita', 'Sandy']
```

This output may not be exactly what you had in mind. But don't worry: Python offers lots of ways to display lists.

### Referencing list items by position

Each item in a list has a position number, starting with 0, even though you don't see any numbers. You can refer to any item in the list by its number using the name for the list followed by a number in square brackets. In other words, use this syntax:

```
listname[x]
```

Replace `listname` with the name of the list you're accessing and replace x with the position number of the item you want. Remember, the first item is always 0, not 1. For example, in the following first line, we define a list named students, and then print item number 0 from that list. The result, when executing the code, is the name Mark displayed:

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
print(students[0])
```

When reading list items aloud, professionals use the word sub before the number. For example, students[0] would be spoken as “students sub zero.”

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_152_0.png)

The next example shows a list named scores. The print() function prints the value of scores[4], which is 84 in this example. Remember, the first item is always at position 0. So scores[0] is 88, scores[1] is 92 and so forth.

```
scores = [88, 92, 78, 90, 84]
print(scores[4])
84
```

If you try to access a list item that doesn’t exist, you get a list index out of range error. The index part is a reference to the number inside the square brackets. For example, Figure 3-1 shows a little experiment in a Jupyter notebook where we created a list of scores and then tried to print scores[5]. It failed and generated an error because the list has no scores[5]. It has only scores[0], scores[1], scores[2], scores[3], and scores[4] because the counting always starts at 0 with the first item in the list.

```
# Define a list of numbers.
scores = [88, 92, 78, 90, 84]
print(scores[5])

---------------------------------------------------------------------------
IndexError                                Traceback (most recent call last)
<ipython-input-9-2d40b34f54a3> in <module>()
      5
----> 7 print(scores[5])
      ...
      7 print(scores[5])

IndexError: list index out of range
```

FIGURE 3-1: An index out-of-range error occurs because scores[5] doesn't exist.

Speeding Along with Lists and Tuples

### REALLY, REALLY LONG LISTS

All the lists in this chapter are short to make the examples easy and manageable. In real life, however, your lists might contain hundreds or even thousands of items that change frequently. Typing such long lists in the code directly would make the code difficult to work with. Instead, you'd store such lists in external files or external databases, where everything is easier to manage.

All the techniques you learn in this chapter apply to lists stored in external files. The only difference is that you have to write code to pull the data into the list first. But before you start tackling big lists, you need to know all the techniques for working with lists of any size. So stick with this chapter before you move on to managing external data. You'll be glad you did.

### Looping through a list

To access each item in a list, just use a `for` loop with this syntax:

```
for x in list:
```

Replace `x` with a variable name of your choosing. Replace `list` with the name of the list.

An easy way to make the code readable is to always use a plural for the list name (such as `students`, `scores`). Then you can use the singular name (`student`, `score`) for the variable name. You don't need to use subscript numbers (numbers in square brackets) with this approach, either. For example, the following code prints each score in the scores list:

```
for score in scores:
    print(score)
```

Remember to always indent the code that's to be executed in the loop. Figure 3-2 shows a more complete example, in which you can see the result of running the code in a Jupyter notebook.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_153_0.png)

FIGURE 3-2
Looping through
a list.

### Seeing whether a list contains an item

If you want your code to check the contents of a list to see whether it already contains some item, use `in` `listname` in an `if` statement or a variable assignment. For example, the code in Figure 3-3 creates a list of names. Then, two variables store the results of searching the list for the names Anita and Bob. Printing the contents of each variable displays `True` for the one where the name Anita is in the list. The test to see whether Bob is in the list proves `False`.

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
# Is Anita in the list?
has_anita = "Anita" in students
print(has_anita)
# Is Bob in the list?
has_bob = "Bob" in students
print(has_bob)
True
False
```

FIGURE 3-3: Seeing whether an item is in a list.

### Getting the length of a list

To determine how many items are in a list, use the len() function (short for length). Put the name of the list inside the parentheses. For example, type the following code in a Jupyter notebook or at the Python prompt or whatever:

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
print(len(students))
```

Running that code produces this output:

```
5
```

The list has five items, though the index of the last item is always 1 less than the list’s length, because Python starts counting at 0. So the last item, Sandy, is stored in students[4] and not students[5].

### Adding an item to the end of a list

When you want your code to add an item to the end of a list, use the .append() method with the value you want to add inside the parentheses. You can use either a variable name or a literal value. For instance, in Figure 3-4, the line students.append("Goober") adds the name Goober to the list. The line students.append(new_student) adds whatever is stored in the new_student variable to the list. The .append() method always adds to the end of the list. So when you print the list, those two new names are at the end.
