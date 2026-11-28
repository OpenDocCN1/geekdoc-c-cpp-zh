# # Python Escape Characters Reference Sheet

In Python, escape characters are special characters with a specific meaning or interpretation that are used to alter the normal functionality of characters or strings. In Python, escape characters allow us to insert non-printable characters, special symbols, or reserved keywords into strings without ambiguity or misinterpretation. They are used to get away from or remove the special meaning of certain characters.

Assume you have a variable 'name' that you want to use as a part of another variable. This new variable, however, should not be treated as 'name', but rather as another string such as 'first name' or 'last name'. In this case, you need to escape the special character 'name' with some other character like ^, \, /, etc., so that Python interprets it accordingly and not as an individual character. This Cheat Sheet will show you how to use escape characters in Python.

| Syntax | Basic Meaning | Examples of Operation in Python |
|---|---|---|
| `\'` | Escape Single Quotes | `# Escaping single quotes
>>> print('It\'s "This Cheat Sheet"\'s great!')
# OUTPUT:
# I said, 'This Cheat Sheet\'s great.'` |
| `\"` | Escape Double Quotes | `# Escaping double quotes
>>> print("It's '"This Cheat Sheet'"s great!")
# OUTPUT:
# I said, "This Cheat Sheet's great."` |
| `\t` | Insert Tab spaces | `# Letters = Easy\\t1234\\tPython
>>> print(letters)
# OUTPUT:
# Easy 1234 Python
# default tab-size is 8` |
| `\n` | New Line (Line Break) | `# print("This\\nis\\name example")
# OUTPUT:
# This Is
# name example` |
| `\\` | Insert a Backslash | `# print("I \\\\ Love \\\\ Python")
# OUTPUT:
# I \\ Love \\ Python` |
| `\b` | Backspace takes cursor one position backward | |
| `"r" or "^r"` | Raw String to ignore escape sequence | `# print(r"This \\is\\another example")
>>> This is another example` |