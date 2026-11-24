
## IN THIS CHAPTER

- Defining and using lists
- Working with sets of information
- What's a tuple and who cares?
- When tuples are ideal
- How to make a tuple
- Accessing a tuple's data

## Chapter 3

### Speeding Along with Lists and Tuples

Sometimes in code you work with one item of data at a time, such as a person's name or a unit price or a username. There are also plenty of times where you work with larger sets of data, like a list of people's names or a list of products and their prices. These sets of data are often referred to as lists or arrays in most programming languages.

Python has lots of really great ways for dealing with all kinds of data collections in easy, fast, and efficient ways. You learn about those in this chapter. As always, I encourage you to follow along hands-on in a Jupyter notebook or .py file as you read this chapter. The “doing” really helps with the “understanding” part, and helps it all to sink in better.

### Defining and Using Lists

The simplest data collection in Python is a list. We provided examples of these in the previous chapter. A list is any list of data items, separated by commas, inside square brackets. Typically, you assign a name to the list using an = sign, just as you would with variables. If the list contains numbers, then don't use quotation marks around them. For example, here is a list of test scores:

```
scores = [ 88, 92, 79, 93, 85, 94 ]
```

If the list contains strings then, as always, those strings should be enclosed in single or double quotation marks, as in this example:

```
students = [ "Mark", "Amber", "Todd", "Anita", "Sandy" ]
```

To display the contents of a list on the screen, you can print it just as you would print any regular variable. For example, executing `print(students)` in your code after defining that list shows this on the screen.

```
[ 'Mark', 'Amber', 'Todd', 'Anita', 'Sandy' ]
```

This may not be exactly what you had in mind. But don't worry, Python offers lots of great ways to access data in lists and display it however you like.

### Referencing list items by position

Each item in a list has a position number, starting with zero, even though you don't see any numbers. You can refer to any item in the list by its number using the name for the list followed by a number in square brackets. In other words, use this syntax:

```
listname[x]
```

### REALLY, REALLY LONG LISTS

All the lists in this chapter are short to make the examples easy and manageable. In real life, however, you may have lists containing hundreds or even thousands of items that change frequently. These kinds of lists you wouldn't type into the code directly because doing so makes the code difficult to work with. You'll more likely store such lists in an external file or external database where everything is easier to manage.

All the techniques you learn in this chapter apply to lists that are stored in external files. The only difference is that you have to write code to pull the data into the list first. This is a lot easier than trying to type every list directly into the code. But before you start tackling those really huge lists, you need to know all the techniques for working with them. So stick with this chapter before you try moving on to managing external data. You'll be glad you did.

Replace listname with the name of the list you're accessing and replace x with the position number of item you want. Remember, the first item is always number zero, not one. In the first line below, I define a list named students, and then print item number zero from that list. The result, when executing the code, is that the name Mark is displayed.

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
print(students[0])
Mark
```

When reading access list items, professionals use the word sub before the number. For example, students[0] would be spoken as students sub zero.

This next example shows a list named scores. The print() function prints the position number of the last score in the list, which is 4 (because the first one is always zero).

```
scores = [88, 92, 78, 90, 84]
print(scores[4])
84
```

If you try to access a list item that doesn't exist, you get an “index out of range” error. The index part is a reference to the number inside the square brackets. For example, Figure 3-1 shows a little experiment in a Jupyter notebook where we created a list of scores and then tried to print scores[5]. It failed and generated an error because there is no scores[5]. There’s only scores[0], scores[1], scores[2], scores[3], and scores[4] because the counting always starts at zero with the first one on the list.

![](img/dcee1ad8be3cf272156328b546ca6285_166_0.png)

### Looping through a list

To access each item in a list, just use a for loop with this syntax:

```
for x in list:
```

Replace x with a variable name of your choosing. Replace list with the name of the list. An easy way to make the code readable is to always use a plural for the list name (such as students, scores). Then you can use the singular name (student, score) for the variable name. You don’t need to use subscript numbers (numbers in square brackets) with this approach either. For example, the following code prints each score in the scores list:

```
for score in scores:
    print(score)
```

Remember to always indent the code that’s to be executed within the loop. Figure 3-2 shows a more complete example where you can see the result of running the code in a Jupyter notebook.

![](img/dcee1ad8be3cf272156328b546ca6285_167_0.png)

### Seeing whether a list contains an item

If you want your code to check the contents of a list to see whether it already contains some item, use in listname in an if statement or a variable assignment. For example, the code in Figure 3-3 creates a list of names. Then, two variables store the results of searching the list for the names Anita and Bob. Printing the contents of each variable shows True for the one where the name (Anita) is in the list. The test to see whether Bob is in the list proves False.

![](img/dcee1ad8be3cf272156328b546ca6285_168_0.png)

### Getting the length of a list

To determine how many items are in a list, use the len() function (short for length). Put the name of the list inside the parentheses. For example, type the following code into a Jupyter notebook or Python prompt or whatever:

```
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
print(len(students))
```

Running that code produces this output:

```
5
```

There are indeed five items in the list, though the last one is always one less than the number because Python starts counting at zero. So the last one, Sandy, actually refers to students[4] and not students[5].

### Adding an item to the end of a list

When you want your code to add a new item to the end of a list, use the .append() method with the value you want to add inside the parentheses. You can use either a variable name or a literal value inside the quotation marks. For instance, in Figure 3-4 the line that reads students.append("Goober") adds the name Goober to the list. The line that reads students.append(new_student) adds whatever new name is stored in the variable named new_student to the list. The .append() method always adds to the end of the list. So when you print the list you see those two new names at the end.

```
# Create a list of strings (names).
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
# Add the name Goober to the list
students.append("Goober")
new_student = "Amanda"
# Add whatever name is in new_student to the list.
students.append(new_student)
# Print the entire list
print(students)
['Mark', 'Amber', 'Todd', 'Anita', 'Sandy', 'Goober', 'Amanda']
```

FIGURE 3-4: Appending two new names to the end of the list.

You can use a test to see whether an item is in a list and then append it only when the item isn’t already there. For example, the code below won’t add the name Amber to the list because that name is already in the list:

```
student_name = "Amanda"
# Add student_name but only if not already in the list.
if student_name in students:
    print (student_name + " already in the list")
else:
    students.append(student_name)
    print (student_name + " added to the list")
```

### Inserting an item into a list

Although the append() method allows you to add an item to the end of a list, the insert() method allows you to add an item to the list in any position. The syntax for insert() is

```
listname.insert(position, item)
```

Replace listname with the name of the list, position with the position at which you want to insert the item (for example, 0 to make it the first item, 1 to make it the second item, and so forth). Replace item with the value, or the name of a variable that contains the value, that you want to put into the list.

For example, the following code makes Lupe the first item in the list:

```
# Create a list of strings (names).
students = ["Mark", "Amber", "Todd", "Anita", "Sandy"]
