Here's an output example:

```
Who's your favorite Shrek character? d0nkey
You won 200 ogre points!
```

# TRY IT OUT 18-3

Write a program that prompts the user with a yes/no question, such as “Can you paint with all the colors of the wind?” Create a program that accepts y, yes, n, or no using any casing as valid answers. If the answer is invalid, ask the user to re-enter her answer.

# Character Coding with Unicode

All computer data (including text) are stored as binary sequences of 0s and 1s. The letter A for example is 01000001. The mapping between a character and its binary representation is called _encoding_.

_Unicode_ is a universal encoding scheme that lets you encode more than a million characters from many languages. Each character is assigned a unique number (called a _code point_). For example, the code point for character A is 65, and the code-point for the dollar sign $ is 36. The `GetCharacterCode()` method returns a character's code point. But the `GetCharacter()` method does the opposite; when you give it a character's code point, it returns the corresponding character.

Enter and run the program in Listing 18-3:

```
1 ' CharCode.sb
2 str = "AbAb12"
3 For N = 1 To Text.GetLength(str)
4   ch = Text.GetSubText(str, N, 1) ' Gets the Nth character
5   code = Text.GetCharacterCode(ch) ' Gets its code point
6   TextWindow.WriteLine(ch + " : " + code ) ' Displays ch and its code point
7 EndFor
```

# Listing 18-3: Demonstrating the GetCharacterCode() method

Line 2 defines a string that contains six characters. Line 3 starts a For loop that accesses each of these characters; `GetLength()` sets the upper limit of the loop. Each iteration of the loop reads one character from the string and saves it in a variable named `ch` (line 6). Then the loop gets the Unicode code point for that character and saves it in the `code` variable (line 5). Line 6 displays the character and its code point. When you run this program, you'll see the following output:

```
A: 65
B: 66
```