method tokenizes the string using white-space characters as delimiters. (White-space characters are the space, tab, linefeed, carriage-return, formfeed, vertical-tab, and newline characters.) The method returns a string array, with each element of the array containing one of the tokens. The following code shows an example:

```
1 // Create a String to tokenize.
2 string str = "one two three four";
3
4 // Get the tokens from the string.
5 string[] tokens = str.Split(null);
6
7 // Display each token.
8 foreach (string s in tokens)
9 {
10   MessageBox.Show(s);
11 }
```

Let's take a closer look at the code:

+   - Line 2 declares a string variable named str, initialized with the string "one two three four".
+   - Line 5 declares a string array named tokens. The tokens array is initialized with the array that is returned from the str.Split(null) method call. After this statement executes, the tokens array will have four elements, containing the strings "one", "two", "three", and "four".
+   - The foreach loop in lines 8–11 displays each of the tokens array's elements in message boxes. When the loop executes, four message boxes will be displayed, one after the other, showing the strings "one", "two", "three", and "four".

The second way that we call the Split method is to pass a char array as an argument. Each element of the char array is used as a delimiter. The following code shows an example:

```
1 // Create a String to tokenize.
2 string str = "one;two;three;four";
3
4 // Create an array of delimiters.
5 char[] delim = { ';' };
6
7 // Get the tokens from the string.
8 string[] tokens = str.Split(delim);
9
10 // Display each token.
11 foreach (string s in tokens)
12 {
13   MessageBox.Show(s);
14 }
```

Let's take a closer look at the code:

+   - Line 2 declares a string variable named str, initialized with the string "one;two;three;four".
+   - Line 5 declares a char array named delim. Notice that the initialization list contains only one character. The delim array has one element, containing the ';' character.
+   - Line 8 declares a string array named tokens. The tokens array is initialized with the array that is returned from the str.Split(delim) method call. After this statement executes, the tokens array will have four elements, containing the strings "one", "two", "three", and "four".
+   - The foreach loop in lines 11–14 displays each of the tokens array's elements in message boxes. When the loop executes, four message boxes will be displayed, one after the other, showing the strings "one", "two", "three", and "four".