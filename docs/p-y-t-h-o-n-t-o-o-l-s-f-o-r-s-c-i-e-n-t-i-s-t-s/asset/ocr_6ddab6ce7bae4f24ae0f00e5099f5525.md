Generally, Python's default interning is more than sufficient, but you should never rely on it. If you ever need to ensure that a string is interned, import the system module (import sys) and use the sys.intern() method, with your string in the parentheses (see https://docs.python.org/3/library/sys.html).

# Using f-Strings

You can use f-strings (see the section “String Formatting” on page 192) with variables. Just prefix the assignment with f, followed by a starting single or double quotation mark. Place the variables that you want to use within curly brackets and then add the ending quotation mark. Here’s an example:

```
In [34]: first_component = 'hydrogen'
In [35]: second_component = 'sulfide'
In [36]: compound = f'{first_component} {second_component}'
In [37]: print(compound)
hydrogen sulfide
```

You can even format the strings within the assignment statement. For example:

```
In [38]: compound = f'{first_component.title()} {second_component.title()}'
In [39]: print(compound)
Hydrogen Sulfide
```

In this case, we called the title() string method on each variable in the curly brackets. This method capitalizes the first letter in a word and converts the remaining letters to lowercase.

# Naming Variables

Programs are read far more often than they’re written. Your code should be as readable as possible, and not just for other users, but for yourself. It’s all too common to return to a program you wrote months ago and have no idea how it works.

A common saying is that “code should be self-documenting.” This means that readers should be able to understand your code without relying on explanatory comments. To make your code “self-documenting,” you’ll want to pay a lot of attention to how you name variables. This involves ensuring that your names are legal and making them as logical and compact as possible.

There are three main rules for naming variables:

+   - Variables can contain only letters, numbers, or underscores (_)
+   - The first character cannot be a number
+   - The name cannot be a reserved keyword