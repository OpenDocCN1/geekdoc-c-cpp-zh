| Variable Name | Comment |
|---|---|
| canVolume1 | Variable names consist of letters, numbers, and the underscore character. |
| x | In mathematics, you use short variable names such as x or y. This is legal in Python, but not very common, because it can make programs harder to understand (see Programming Tip 2.1 on page 36). |
| CanVolume | Caution: Variable names are case sensitive. This variable name is different from canVolume, and it violates the convention that variable names should start with a lowercase letter. |
| 6pack | Error: Variable names cannot start with a number. |
| can volume | Error: Variable names cannot contain spaces. |
| class | Error: You cannot use a reserved word as a variable name. |
| 1tr/fl.oz | Error: You cannot use symbols such as / or. |

+   3. Names are **case sensitive**, that is, `canVolume` and `canvolume` are different names.

+   4. You cannot use **reserved words** such as `if` or `class` as names; these words are reserved exclusively for their special Python meanings. (See Appendix C for a listing of all reserved words in Python.)

These are firm rules of the Python language. There are two “rules of good taste” that you should also respect.

+   1. It is better to use a descriptive name, such as `cansPerPack`, than a terse name, such as `cp`.

By convention, variable names should start with a lowercase letter.

+   2. Most Python programmers use names for variables that start with a lowercase letter (such as `cansPerPack`). In contrast, names that are all uppercase (such as `CAN_VOLUME`) indicate constants. Names that start with an uppercase letter are commonly used for user-defined data types (such as `GraphicsWindow`).

Table 2 shows examples of legal and illegal variable names in Python.

# ## 2.1.4 Constants

Use constants for values that should remain unchanged throughout your program.

A constant variable, or simply a **constant**, is a variable whose value should not be changed after it has been assigned an initial value. Some languages provide an explicit mechanism for marking a variable as a constant and will generate a syntax error if you attempt to assign a new value to the variable. Python leaves it to the programmer to make sure that constants are not changed. Thus, it is common practice to specify a constant variable with the use of all capital letters for its name.

```
BOTTLE_VOLUME = 2.0
MAX_SIZE = 100
```

By following this convention, you provide information to yourself and others that you intend for a variable in all capital letters to be constant throughout the program. It is good programming style to use named constants in your program to explain numeric values.