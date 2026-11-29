# String Properties and Methods

In JavaScript, every value is also an object, meaning that it may contain properties and methods that you can access in your code. The syntax for accessing properties and methods of objects is the same as Java's and are shown in Example 8.23.

```
object.property
object.method(parameters)
```

# Example 8.23 Syntax template for object properties and methods

String objects provide a number of useful properties and methods. To find the length of a string, use its length property. Empty strings have length 0.

```
var name = "L. Croft";
var len = name.length; // len = 8
```

# Example 8.24 String length property

In addition to the length property, there are a number of methods that the String object provides. A subset of these methods is listed in Table 8.12. Several of these methods have optional parameters; in such cases, the Method Name column lists each way of calling the method. The optional parameters may be included if so desired; if omitted, reasonable default values will be chosen.

| Method Name | Description |
| :--- | :--- |
| charAt(index) | Returns the character at the specified index |
| charCodeAt(index) | Returns the ASCII numeric value of a character |
| String.fromCharCode(value) | Converts an ASCII numeric value into a string |
| indexOf(searchStr) indexOf(searchStr, fromIndex) | Returns the index within the calling string of the first occurrence of search string, or -1 if not found. Starts at index 0 unless fromIndex is specified |
| split(delimiter) split(delimiter, howMany) | Breaks into an array of strings using a delimiter. Returns all matches unless howMany is specified |
| substring(start) substring(start, stop) | Returns the characters between two specified indices. Grabs characters until the end of the string unless stop is specified |
| toLowerCase() | Returns the calling string converted to lower case |
| toUpperCase() | Returns the calling string converted to uppercase |
| trim() | Returns string without leading/trailing whitespace |

# Table 8.12 Useful String methods

# Example Program: Name Converter

Let's write a small program that uses string methods. This program will allow the user to type his/her name in a (firstName lastName) format, then once the user clicks a button, the name will be converted into (LAST NAME, firstInitial) format. Example 8.25 shows the relevant HTML code;