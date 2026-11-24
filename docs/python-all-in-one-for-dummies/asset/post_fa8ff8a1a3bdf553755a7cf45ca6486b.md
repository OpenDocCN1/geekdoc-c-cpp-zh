
However, comments in code aren't strictly for beginners. When working in teams, professionals often use comments to explain to team members what their code is doing. Developers also put comments in their code as notes to themselves so that if they review the code in the future, they can refer to their own notes for reminders on why they did something in the code. Because a comment isn't code, your wording can be anything you want. However, to be identified as a comment, you must do one of the following:

- >> Start the text with a pound sign (#)
- >> Enclose the text in triple quotation marks (""" or """)

If the comment is short (one line), the leading pound sign is sufficient. Often you'll see the pound sign followed by a space, as in the next example, but the space is optional:

```
# This is a Python comment
```

To type a Python comment into your own code

- 1. In VS Code, click next to the 1 under the hello.py tab and type the following:

```
# This is a Python comment in my first Python app.
```

- 2. Press Enter.

The comment you typed appears on line 1, as shown in Figure 4-2. The comment text will be green if you're using the default color theme.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_66_0.png)

FIGURE 4-2: A comment in hello.py.

Although you won't use multiline comments just yet, be aware that you can type longer comments in Python by enclosing them in triple quotation marks. These larger comments are sometimes called docstrings and often appear at the top of a Python module, function, class, or method definition, which are app building blocks that you discover in Book 2. It isn't necessary to type one right now, but here's an example of what one may look like in Python code:

```
"""This is a multiline comment in Python.
This type of comment is sometimes called a docstring.
A docstring starts with three double-quotation marks, and also ends with
three double quotation marks. """
```

At the beginning and end of the comment, you can use three single quotation marks, rather than three double quotation marks, if you prefer.

In VS Code, comments are usually colored differently than code. Short comments that start with # are green, and docstrings are brown, to help them stand out from the Python code that you run.

You can have an unlimited number of comments in your code. If you're waiting for something to happen after you type a comment . . . don't! When you're working in an editor like this, code doesn't do anything until you run it. And right now, all we have is a comment, so even if we did run this code, nothing would happen because comments are for human readers, not computers. Before you start typing code, you need to start with the absolute basics, which would be . . .

## Understanding Python Data Types

You deal with written information all the time and probably don't think about the difference between numbers and text. Numbers are amounts, such as 10 or 123.45. Text consists of letters and words. For computers, the big difference is that they can do arithmetic (add, subtract, multiply, divide) with numbers, but not with letters and words.

For example, everyone knows that 1+1 = 2. The same doesn't apply to letters and words. The expression A+A doesn't necessarily equal B or AA or anything else because unlike numbers, letters and words aren't quantities. You can buy 12 apples at the store, because 12 is a quantity, a number. You can't buy a snorkel apples because a snorkel is a thing — it's not a quantity, a number, or a scalar value.

### Numbers

Numbers in Python must start with a number digit, (0–9); a dot (period), which is a decimal point; or a hyphen (-) used as a negative sign for negative numbers. A number can contain only one decimal point. It should not contain letters, spaces, dollar signs, or anything else that isn't part of a normal number. Table 4-1 shows examples of good and bad Python numbers.

### TABLE 4-1 Examples of Good and Bad Python Numbers

| Number | Good or Bad? | Reason |
|---|---|---|
| 1 | Good | A whole number (integer) |
| 1.1 | Good | A number with a decimal point |
| 1234567.89 | Good | A large number with a decimal point and no commas |
| -2 | Good | A negative number, as indicated by the starting hyphen |
| .99 | Good | A number that starts with a decimal point because it's less than 1 |
| $1.99 | Bad | Contains a $ |
| 12,345.67 | Bad | Contains a comma |
| 1101 3232 | Bad | Contains a space |
| 91740-3384 | Bad | Contains a hyphen |
| 123-45-6789 | Bad | Contains two hyphens |
| 123 Oak Tree Lane | Bad | Contains spaces and words |
| (267)555-1234 | Bad | Contains parentheses and hyphens |
| 127.0.0.1 | Bad | Only one decimal point is allowed |

> If you're worried that the number rules won't let you work with dollar amounts, zip codes, addresses, or anything else, stop worrying. You can store and work with all kinds of information, as you'll see shortly.

> The vast majority of numbers you use will probably match one of the first four examples of good numbers. However, if you happen to be looking at code used for more advanced scientific or mathematical applications, you may occasionally see numbers that contain the letter e or the letter j. That's because Python supports three different types of numbers, as discussed in the sections that follow.

### Integers

An integer is any whole number, positive or negative. There is no limit to its size. Numbers such as 0, -1, and 99999999999999 are all perfectly valid integers. From your perspective, an integer is just any valid number that doesn't contain a decimal point.

### Floats

A floating-point number, often called a float, is any valid number that contains a decimal point. Again, there is no size limit: 1.1 and -1.1 and 123456.789012345 are all perfectly valid floats.

If you work with very large scientific numbers, you can put an `e` in a number to indicate the power of 10. For example, `23e1000` is a valid number, and will be treated as a float even if there's no decimal point. If you're familiar with scientific notation, you know `234e3` is `234,000` (replace the `e3` with three zeroes). If you're not familiar with scientific notation, don't worry about it. If you're not using it in your day-to-day work, chances are you'll never need it in Python either.

If you're not familiar with huge numbers, `234e1000` means `234 x 10^1000` (the letter `e` means "exponent." Also, when typing numbers greater than `999`, never include commas. For example, `1000` is correct, but `1,000` won't work. Similarly, `100000` would work for a million, but `1,000,000` would fail because of the commas.

### Complex numbers

Just about any kind of number can be expressed as an integer or a float, so being familiar with those is sufficient for just about everyone. Note, though, that Python also supports _complex numbers_. These bizarre little charmers always end with the letter `j`, which is the imaginary part of the number. If you have no idea what we're talking about, you're normal — only people deep in math land care about complex numbers. If you've never heard of them before now, chances are you won't be using them in your computer work or Python programming. But if you see something like `z = 2+3j`, that `j` after the `3` indicates that `3` is to be treated as imaginary.

### Words (strings)

Strings are sort of the opposite of numbers. With numbers, you can add, subtract, multiply, and divide because the numbers represent quantities. Strings are for just about everything else. A name, address, or kind of text you see every day would be a string in Python (and in computers in general). It's called a _string_ because it's a string of characters (letters, spaces, punctuation marks, and maybe some numbers). To us, a string usually has some meaning, such as a person's name or address. But computers don't have eyes to see with or brains to think with or any awareness that humans even exist, so to a computer, if a piece of information is not something on which it can do arithmetic, it's just a string of characters.

Unlike numbers, a string must always be enclosed in quotation marks. You can use either double (`"`) or single (`'`) quotation marks. All the following are valid strings:

```
"Hi there, I am a string"
'Hello world'
"123 Oak Tree Lane"
```
