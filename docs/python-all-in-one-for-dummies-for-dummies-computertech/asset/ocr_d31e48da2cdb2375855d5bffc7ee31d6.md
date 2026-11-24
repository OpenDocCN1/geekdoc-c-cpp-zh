```
```python
# Create a list of strings.
grades = ["CD", "AB", "A", "D", "C", "B", "C"]

# Decide what to look for
look_for = "F"

# See if the item is in the list.
if look_for in grades:
    # If it's in the list, get and show the index.
    # If it's not in the list, get and show the index.
    print(str(look_for) + " is at index " + str(grades.index(look_for)))
else:
    # If not in the list, don't even try for index number.
    print(str(look_for) + " isn't in the list.")
```
```

# # Alphabetizing and sorting lists

Python offers a sort() method for sorting lists. In its simplest form, it alphabetizes the items in the list (if they're strings). If the list contains numbers, they're sorted smallest to largest. For a simple sort like that, just use sort() with empty parentheses:

```
```python
listname.sort()
```
```

Replace listname with the name of your list. Figure 3-9 shows an example using a list of strings and a list of numbers. We created a new list for each of them simply by assigning each sorted list to a new list name. Then the code prints the contents of each sorted list.

![](bbox=[0.21, 0.6, 0.69, 0.82])

> > **TIP**
> > If your list contains strings with a mixture of uppercase and lowercase letters, and if the results of the sort don't look right, try replacing .sort() with .sort(key=lambda s: s.lower()) and then running the code again. See Book 2, Chapter 5 if you're curious about the details of this.