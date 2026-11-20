# Visual C# String Methods

In addition to methods for strings associated with controls, Visual C# offers a powerful set of methods to work with string type variables. You should become familiar with these methods.

To determine the number of characters in (or length of) a string variable, we use the Length property. Using myString as example: myString = “Read Learn Visual C# ****!”;

```
lenString = myString.Length;
```

lenString will have a value of 26. The location of characters in the string is zero-based. That is, the individual characters for this string start at character 0 and end at character 25.

Many times, you need to extract single characters from string variables. To do this, you specify the array index of the desired character in the string. Recall, characters in a string start at character 0 and extend to the length of the string minus 1. To determine the character (myChar) at position n in a string myString, use: myChar = myString[n];

For example:

```
myString = “Read Learn Visual C# ****!”;
myChar = myString[5];
```

will return the char type variable ‘L’ in myChar.

You can also extract substrings of characters. The Substring method is used for this task. You specify the string, the starting position and the number of characters to extract. This example starts at character 2 and extracts 6 characters: myString = “Read Learn Visual C# ****!”;

```
midString = myString.Substring(2, 6);
```

The midString variable is equal to “ad Lea”

Perhaps, you just want a far left portion of a string. Use the Substring method with a starting position of 0. This example extracts the 3 left-most characters from a string: myString = “Read Learn Visual C# ****!”;

```
leftString = myString.Substring(0, 3);
```

The leftString variable is equal to “Rea”