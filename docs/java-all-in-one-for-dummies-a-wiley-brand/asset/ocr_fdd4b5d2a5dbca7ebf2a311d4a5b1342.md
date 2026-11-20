# The Immutable pattern

Many applications can benefit from classes that describe immutable objects. An immutable object is an object that, once created, can never be changed. The String class is the most common example of an immutable object. After you create a String object, you can't change it. Suppose that you're designing a game in which the playing surface has fixed obstacles, such as trees. You can create the Tree class by using the Immutable pattern. The constructor for the Tree class could accept parameters that define the size, type, and location of the tree. But after you create the tree, you can't move it.

+   Follow these three simple rules for creating an immutable object:
+   1. Provide one or more constructors that accept parameters to set the initial state of the object.
+   2. Don't allow any methods to modify any instance variables in the object. Set instance variables with constructors and then leave them alone.
+   3. Any method that modifies the object should do so by creating a new object with the modified values. Then this method returns the new object as its return value.

+   Strings can include escape sequences that consist of a slash followed by another character. The most common escape sequences are \n for new line and \t for tab. If you want to include a slash in a string, you must use the escape sequence \\. Here is a complete list of all the escape sequences you can use:

| Escape Sequence | Explanation |
|---|---|
| \n | Newline |
| \t | Tab |
| \b | Backspace |
| \r | Carriage return |
| \f | Form feed |
| \' | Apostrophe |
| \" | Quotation mark |
| \\ | Backslash |

+   Strings and characters are different. String literals are marked by quotation marks; character literals are marked by apostrophes. Thus, "a" is a string literal that happens to be one character long. By contrast, 'a' is a character literal.

+   You can combine, or concatenate, strings by using the + operator, like this:

```
String line2 = line1 + "\nwhat a beautiful day!";
```