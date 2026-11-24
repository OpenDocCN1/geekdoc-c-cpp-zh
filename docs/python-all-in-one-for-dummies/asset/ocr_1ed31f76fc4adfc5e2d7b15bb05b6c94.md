Replace `listname` with the name of the list you're accessing and replace x with the position number of the item you want. Remember, the first item is always 0, not 1. For example, in the following first line, we define a list named students, and then print item number 0 from that list. The result, when executing the code, is the name Mark displayed:

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
print(students[0])
```

When reading list items aloud, professionals use the word sub before the number. For example, students[0] would be spoken as “students sub zero.”

![](bbox=[0.17, 0.24, 0.23, 0.31])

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