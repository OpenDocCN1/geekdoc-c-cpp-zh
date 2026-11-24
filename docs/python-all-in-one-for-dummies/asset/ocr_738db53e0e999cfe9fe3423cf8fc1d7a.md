```
del letters[2]
print(letters)
```

Running that code shows the list again, as follows:

```
['A', 'B', 'D', 'E', 'F', 'G']
```

The letter C has been deleted, which is the correct item to delete because letters are numbered 0, 1, 2, 3, and so forth.

You can also use del to delete an entire list by removing the square brackets and the index number. For example, the code in Figure 3-6 creates a list and then deletes it. Trying to print the list after the deletion causes an error because the list no longer exists when the print() statement is executed. Note that unlike pop, which returns the item you deleted, del just deletes without returning anything.

![](bbox=[0.253, 0.396, 0.752, 0.603])

FIGURE 3-6: Deleting a list and then trying to print it causes an error.

# Clearing out a list

If you want to delete the contents of a list but not the list itself, use .clear(). The list still exists, but it contains no items. In other words, it’s an empty list. The following code shows how you could test this. Running the code displays [] at the end, which lets you know the list is empty:

```
# Create a list of strings.
letters = ["A", "B", "C", "D", "E", "F", "G"]
# Clear the list of all entries.
letters.clear()
# Show me the new list.
print(letters)

[]
```