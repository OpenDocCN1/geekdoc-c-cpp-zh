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

# Getting the length of a list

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

# Adding an item to the end of a list

When you want your code to add an item to the end of a list, use the .append() method with the value you want to add inside the parentheses. You can use either a variable name or a literal value. For instance, in Figure 3-4, the line students.append("Goober") adds the name Goober to the list. The line students.append(new_student) adds whatever is stored in the new_student variable to the list. The .append() method always adds to the end of the list. So when you print the list, those two new names are at the end.