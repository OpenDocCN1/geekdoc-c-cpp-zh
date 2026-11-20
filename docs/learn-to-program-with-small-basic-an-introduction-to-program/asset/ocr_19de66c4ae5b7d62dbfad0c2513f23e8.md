# The GetSubText() Method

You can use GetSubText() to extract text from any position in a string. This method takes three arguments: the source string to get your substring from, the starting position of the substring, and the length of the substring you want.

To understand how this method works, look at Figure 18-2.

![](bbox=[0.1, 0.19, 0.88, 0.26])

The first character has a position of 1, the second character has a position of 2, and so on. Now consider the following examples:

```
1 myString = "The quick brown fox"
2 res = Text.GetSubText(myString, 1, 3) ' res = "The"
3 res = Text.GetSubText(myString, 0, 3) ' res = ""
4 res = Text.GetSubText(myString, 17, 3) ' res = "fox"
5 res = Text.GetSubText(myString, 17, 4) ' res = "fox"
```

Line 2 gets a substring of length 3 starting at position 1, which returns the string "The". Line 3 fails to get a substring that starts at position 0 because the first valid position is 1. Instead, it returns an empty string. Line 4 gets the three-letter substring that starts at position 17, which returns "fox". Line 5 requests a substring of length 4 starting at position 17. Because that substring extends beyond the end of the string, the length is cut short and the method returns "fox", whose length is 3.

You can use GetSubText() inside a For loop to access the individual characters of a string. For example, the following code writes each character of strIn on a new line. Enter and run this code to make sure you understand how it works:

```
strIn = "Pirate squids hate hotdogs."
For N = 1 To Text.GetLength(strIn) ' For each character
  ch = Text.GetSubText(strIn, N, 1) ' Gets the character at position N
  TextWindow.WriteLine(ch) ' Displays it on a new line
EndFor
```

The loop counter, N, runs from 1 to the end of the string. Each iteration requests a substring of length 1 (a single character) that starts at position N and displays that character.

# The GetSubTextToEnd() Method

The GetSubTextToEnd() method is similar to GetSubText() except it returns a substring from one position all the way to the end of the string. It takes