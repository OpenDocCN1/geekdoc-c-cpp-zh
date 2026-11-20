To remove leading and trailing spaces from a string, use the Trim method. Its use is obvious: myString = " Read Learn Visual C# *****! ";
myString = myString.Trim();

After this, myString = "Read Learn Visual C# *****!" – the spaces at the beginning and end are removed.

You can convert a string variable to an array of char type variables using the ToCharArray method.
Here's an example: myString = "Learn Visual C# *****!";
char[] myArray = myString.ToCharArray();

After this, the array myArray will have 20 elements, myArray[0] = 'L', myArray[1] = 'e', and so on,
up to myArray[19] = '!'. Note you only need declare myArray, you do not need to create (size) it.

Every 'typeable' character has a numeric representation called a Unicode value. To determine the Unicode (myCode) value for a char type variable (named myChar), you simply cast the character to an int type: myCode = (int) myChar;

For example:

```
myCode = (int) 'A';
```

returns the Unicode value (myCode) for the upper case A (65, by the way). To convert a Unicode value (myValue) to the corresponding character, cast the value to a char type:: myChar = (char) myCode;

For example:

```
myChar = (char) 49;
```

returns the character (myChar) represented by a Unicode value of 49 (a "1"). Unicode values are related
to ASCII (pronounced "askey") codes you may have seen in other languages. I think you see that there's
lots to learn about using string variables in Visual C#.