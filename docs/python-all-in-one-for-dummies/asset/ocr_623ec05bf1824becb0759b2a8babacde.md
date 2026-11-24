# Creating a Dictionary

The code for creating a dictionary follows this basic syntax:

```
name = {key:value, key:value, key:value, key:value, ...}
```

The name is a name you make up and generally describes to whom or what the key:value pairs refer. The key:value pairs are enclosed in curly braces. The key is usually a string enclosed in quotation marks, but you can use integers or tuples instead. Each colon (:) separates the key from the value assigned to it. The value is whatever you want to store for that key and can be a number, string, list — pretty much anything. The ellipsis (...) just means that you can have as many key:value pairs as you want. Just remember to separate key:value pairs with commas, as shown in the syntax example.

To make the code more readable, developers often place each key:value pair on a separate line. But the syntax is still the same. The only difference is that a line break follows each comma, as in the following:

```
name = {
    key:value,
    key:value,
    key:value,
    key:value,
    ...
}
```

If you want to try it out, open a Jupyter notebook, a .py file, or a Python prompt and type the following code. Note that we created a dictionary named people that contains multiple key:value pairs, each separated by a comma. The keys and values are strings, so they're enclosed in quotation marks, and each key is separated from its value with a colon. It's important to keep all that straight; otherwise the code won't work — yes, even one missing or misplaced or mistyped quotation mark, colon, comma, or curly brace can mess up the whole thing:

```
people = {
    'htanaka': 'Haru Tanaka',
    'ppatel': 'Priya Patel',
    'bagarcia': 'Benjamin Alberto Garcia',
    'zmin': 'Zhang Min',
    'afarooqi': 'Ayesha Farooqi',
    'hajackson': 'Hanna Jackson',
    'patelpatel': 'Pratyush Aarav Patel',
    'hrjackson': 'Henry Jackson'
}
```