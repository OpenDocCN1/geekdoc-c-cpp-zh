# Suits Values

**INITIAL CLASS DESIGNS:** Let's begin by looking at the simplest classes, which represent the suits and values. They are likely to be nearly identical, with the exception of the particular enum. We can start with **Suits**, because it has a smaller range than **Values**. We would like to be able to construct a suit value from a string or from an integer. As a default, it should use the smallest value. **CLUBS**. We want observers to convert the value to an **int** or a **string**. We can call these responsibilities **toString** and **toInt**. For comparison purposes, we should also provide tests for less than and equal.

A quick walk-through of the responsibilities shows that most of them are straightforward. In **toString** we can use an array of strings, indexed by the **enum** to convert the value to a string. But how do we go in the other direction for the constructor that takes a string? As we've just seen, a **map** is a perfect choice for this task. But there's one more problem. We need to convert an input string into all uppercase to properly match it. We could use a loop to convert the string character-by-character to uppercase, but a quick browsing of the STL reveals an algorithm called **transform** that can do the work for us. Here is a CRC card for this class design:

| Class Name: Suits | Superclass: None | Subclasses: None |
|---|---|---|
| Responsibilities | Collaborations | |
| Create Suits() | | |
| Create Suits(string) | map, transform | |
| Create Suits(int) | | |
| toString() returns string | | |
| toInt() returns int | | |
| Operator < returns bool | | |
| Operator == returns bool | | |

The **Values** class will be identical except for the name, so we don't show its CRC card. Here are the specification files for these two classes, based on the CRC card design. We wait until after we've finished the rest of the design before considering their implementations.