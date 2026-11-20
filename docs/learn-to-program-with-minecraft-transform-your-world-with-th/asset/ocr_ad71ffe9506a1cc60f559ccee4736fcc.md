You'll also learn about functions in this chapter. If you are eagle-eyed, you'll notice that you've seen some functions already: setPos(), setTilePos(), setBlock(), setBlocks(), getPos(), and getTilePos() are all functions—reusable blocks of code that make it easier for you to complete tasks. Pretty cool, huh?

In this chapter's missions, you'll build on the knowledge you've learned so far. You'll print messages to the Minecraft chat using strings and practice inputting data to create objects in your Minecraft world.

# WHAT ARE STRINGS?

A string data type includes any amount of text, from a single letter or symbol—like "a" or "8"—to a large block of text. Each letter, number, or symbol in a string is called a character. When you want to include letters, symbols, words, sentences, or a combination of these things in your program, you use strings.

With the string data type, you can store letters, numbers, and symbols. All strings are enclosed in quotation marks. For example, this is a string:

```
"Look out! There's a zombie behind you!"
```

The following is also a string:

```
'Welcome to my secret base!'
```

Did you catch the slight difference in the way these examples are written? When writing a string, you can use either single or double quotation marks: ' or ". Be careful not to mix quotation marks! If you start a string with a single quote, you must end it with a single quote. If you start with a double quote, end with a double quote. There is a good reason for including both of these options in the Python programming language: for example, if you want to use an apostrophe in your string, you can safely include it if you enclose your string in double quotes.

# THE PRINT() FUNCTION

Displaying text and other information to the user is important for user interaction; otherwise, the user won't know what's going on in your programs. The information you display to the user is called output. To output data to the user's screen, you use the print() function.

To output a message, pass a string to the print() function as an argument:

```
>>> print("String")
```