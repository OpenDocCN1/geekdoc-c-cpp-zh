
## Chapter 1: Working with Strings

### In This Chapter

- Quickly reviewing what you already know about strings
- Examining string class methods
- Working with substrings
- Splitting strings
- Using the StringBuilder and StringBuffer classes
- Using the CharSequence interface

Strings are among the most common types of objects in Java. Throughout this book are various techniques for working with strings. You've seen how to create string variables, how to concatenate strings, and how to compare strings. But so far, I've only scratched the surface of what you can do with strings. In this chapter, I dive deeper into what Java can do with string.

I start with a brief review of what I've covered so far about strings, so that you don't have to go flipping back through the book to find basic information. Then I look at the String class itself and some of the methods it provides for working with strings. Finally, I examine two almost identical classes named StringBuilder and StringBuffer that offer features not available in the basic String class as well as an interface named CharSequence that is implemented by String, StringBuilder, and StringBuffer.

## Reviewing Strings

To save you the hassle of flipping back through this book, the following paragraphs summarize what I present about strings in earlier chapters:

- Strings are reference types, not value types, such as `int` or `boolean`. As a result, a string variable holds a reference to an object created from the `String` class, not the value of the string itself.
- Even though strings aren't primitive types, the Java compiler has some features designed to let you work with strings almost as though they were primitive types. Java lets you assign string literals to string variables, for example, like this:

```
String line1 = "Oh what a beautiful morning!";
```

## The Immutable pattern

Many applications can benefit from classes that describe immutable objects. An immutable object is an object that, once created, can never be changed. The String class is the most common example of an immutable object. After you create a String object, you can't change it. Suppose that you're designing a game in which the playing surface has fixed obstacles, such as trees. You can create the Tree class by using the Immutable pattern. The constructor for the Tree class could accept parameters that define the size, type, and location of the tree. But after you create the tree, you can't move it.

- Follow these three simple rules for creating an immutable object:
- 1. Provide one or more constructors that accept parameters to set the initial state of the object.
- 2. Don't allow any methods to modify any instance variables in the object. Set instance variables with constructors and then leave them alone.
- 3. Any method that modifies the object should do so by creating a new object with the modified values. Then this method returns the new object as its return value.

- Strings can include escape sequences that consist of a slash followed by another character. The most common escape sequences are \n for new line and \t for tab. If you want to include a slash in a string, you must use the escape sequence \\. Here is a complete list of all the escape sequences you can use:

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

- Strings and characters are different. String literals are marked by quotation marks; character literals are marked by apostrophes. Thus, "a" is a string literal that happens to be one character long. By contrast, 'a' is a character literal.

- You can combine, or concatenate, strings by using the + operator, like this:

```
String line2 = line1 + "\nwhat a beautiful day!";
```

- You can also use the + operator with strings, like this:
  line2 += "\nI've got a beautiful feeling";

- When a primitive type is used in a concatenation expression, Java automatically converts the primitive type to a string. Thus Java allows the following:
  int empCount = 50;
  String msg = "Number of employees: " + empCount;

- The various primitive wrapper classes (such as Integer and Double) have parse methods that can convert string values to numeric types. Here's an example:
  String s = "50";
  int i = Integer.parseInt(s);

- You can't compare strings by using the equality operator (==). Instead, you should use the equals method. Here's an example:
  if (lastName.equals("Lowe"))
      System.out.println("This is me!");

- The String class also has an equalsIgnoreCase method that compares strings without considering case. Here's an example:
  if (lastName.equalsIgnoreCase("lowe"))
      System.out.println("This is me again!");

## Using the String Class

The String class is the class you use to create string objects. It has a whole gaggle of methods that are designed to let you find out information about the string that's represented by the String class. Table 1-1 lists the most useful of these methods.

| Method | Description |
| :--- | :--- |
| char charAt(int) | Returns the character at the specified position in the string. |
| int compareTo(String) | Compares this string to another string, using alphabetical order. Returns -1 if this string comes before the other string, 0 if the strings are the same, and 1 if this string comes after the other string. |
| int compareToIgnoreCase(String) | Similar to compareTo but ignores case. |
| boolean contains(CharSequence) | Returns true if this string contains the parameter value. The parameter can be a String, StringBuilder, or StringBuffer. |
| boolean endsWith(String) | Returns true if this string ends with the parameter string. |
| boolean equals(String) | Returns true if this string has the same value as the parameter string. |
| boolean equalsIgnoreCase(String) | Similar to equals but ignores case. |
| int indexOf(char) | Returns the index of the first occurrence of the char parameter in this string. Returns -1 if the character isn't in the string. |
| int indexOf(String) | Returns the index of the first occurrence of the String parameter in this string. Returns -1 if the string isn't in this string. |
| int indexOf(String, int start) | Similar to indexOf, but starts the search at the specified position in the string. |
| int lastIndexOf(char) | Returns the index of the last occurrence of the char parameter in this string. Returns -1 if the character isn't in the string. |
| int lastIndexOf(String) | Returns the index of the last occurrence of the String parameter in this string. Returns -1 if the string isn't in this string. |
| int lastIndexOf(String, int) | Similar to lastIndexOf, but starts the search at the specified position in the string. |
| int length() | Returns the length of this string. |
| String replace(char, char) | Returns a new string that's based on the original string, but with every occurrence of the first parameter replaced by the second parameter. |
| String replaceAll(String old, String new) | Returns a new string that's based on the original string, but with every occurrence of the first string replaced by the second parameter. Note that the first parameter can be a regular expression. |
| String replaceFirst(String old, String new) | Returns a new string that's based on the original string, but with the first occurrence of the first string replaced by the second parameter. Note that the first parameter can be a regular expression. |
| String[] split(String) | Splits the string into an array of strings, using the string parameter as a pattern to determine where to split the strings. |
| boolean startsWith(String) | Returns true if this string starts with the parameter string. |
| boolean startsWith(String, int) | Returns true if this string contains the parameter string at the position indicated by the int parameter. |
| String substring(int) | Extracts a substring from this string, beginning at the position indicated by the int parameter and continuing to the end of the string. |
| String substring(int, int) | Extracts a substring from this string, beginning at the position indicated by the first parameter and ending at the position one character before the value of the second parameter. |
| char[] toCharArray() | Converts the string to an array of individual characters. |
| String toLowerCase() | Converts the string to lowercase. |
| String toString() | Returns the string as a String (pretty pointless, if you ask me, but all classes must have a toString method). |
| String toUpperCase() | Converts the string to uppercase. |
| String trim() | Returns a copy of the string with all leading and trailing white spaces removed. |
| String valueOf(primitiveType) | Returns a string representation of any primitive type. |
