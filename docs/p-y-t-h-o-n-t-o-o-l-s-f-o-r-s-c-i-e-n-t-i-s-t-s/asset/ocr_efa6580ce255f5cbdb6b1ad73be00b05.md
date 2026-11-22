# Table 8-1: Python's Reserved Keywords (continued)

| Keyword | Description |
|---|---|
| try | Makes a try/except statement |
| while | Creates a while loop |
| with | Simplifies exception handling; auto-closes files after loading |
| yield | Suspends a generator function and returns a value |

You don't need to memorize all of these keywords; Python will raise a SyntaxError if you try to use one as a variable name. Here's what happens if you try to assign the value 5 to the pass keyword:

```
In [40]: pass = 5
  File "<ipython-input-40-85539e450a32>", line 1
    pass = 5
    ^
SyntaxError: invalid syntax
```

You can also view the list of keywords through Python. Just run `import keyword` followed by `keyword.kwlist`.

Besides keywords, you should avoid using the name of one of Python's built-in functions, like `print()` or `id()`, as a variable name. There's nothing to prevent this from happening, however. For example:

```
In [41]: print = 5

In [42]: print
Out[42]: 5
```

You'll regret doing this, as print now refers to the integer 5. If you try to use the print() function, Python will raise an error:

```
In [43]: print("hello, World")
Traceback (most recent call last):
  File "<ipython-input-43-223c92d0779>", line 1, in <module>
    print(print)
TypeError: 'int' object is not callable
```

To fix this, you'll need to delete the print variable using `del(print)`. This will restore the print() function and allow it to work again.

Many of these function names are ones that you'll be tempted to use, such as min, max, sorted, list, set, slice, and sum. We'll look at a list of these built-in functions and their purpose in Chapter 11. In the meantime, you just need to be observant when naming variables. The console and text editor in Spyder will highlight these special names with a unique color. I can't show this in a black-and-white book, but you can see for yourself by entering the following code in the console: