# FIGURE 5-8: Using the alphabetize function in VS Code.

![](bbox=[0.22, 0.06, 0.89, 0.16])

Because the function can't alter the list directly, it first makes a copy of the original list (the one that was passed in) in a new list called sorted_list, with this line of code:

```
sorted_list = original_list.copy()
```

At this point, the sorted_list isn't really sorted, it's still just a copy of the original. The next line of code does the actual sorting:

```
sorted_list.sort()
```

This function actually creates a string with the sorted items separated by commas. So this line creates a new variable name, final_list, and starts it off as an empty string after the = sign (that's two single quotation marks with no space in between).

```
final_list = ""
```

This loop loops through the sorted list and adds each item from the list, separated by a comma and a space, to that final_list string:

```
for name in sorted_list:
    final_list += name + ', '
```

When that's done, if anything was added to final_list at all, it will have an extra comma and a space at the end. So this statement removes those last two characters, assuming the list is at least two characters in length:

```
final_list = final_list[:-2]
```

The next statement just prints the final_list so you can see it.

To call the function, you can pass a list right inside the parentheses of the function, like this:

```
alphabetize(['Schrepler', 'Maier', 'Santiago', 'Adams'])
```