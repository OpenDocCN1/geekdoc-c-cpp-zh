
```java
String string1 = "Jane's Birthday is 05-12-75\n" +
        "Dave's Birthday is 11-04-68\n" +
        "John's Birthday is 04-28-73\n" +
        "Joe's Birthday is 12-17-77";
// match regular expression to string and print matches
Matcher matcher = expression.matcher(string1);

while (matcher.find()) {
    System.out.println(matcher.group());
}
}
}
}
```

Jane's Birthday is 05-12-75
Joe's Birthday is 12-17-77

### Fig. 14.24 | Classes Pattern and Matcher. (Part 2 of 2).

Lines 9–10 create a Pattern by invoking its static method compile. The dot character "." in the regular expression (line 10) matches any single character except a newline. Line 18 creates the Matcher object for the compiled regular expression and the matching sequence (string1). Lines 20–22 use a while loop to iterate through the String. Matcher method find (line 20) attempts to match a piece of the search object to the search pattern. Each call to find starts at the point where the last call ended, so multiple matches can be found. Matcher method lookingAt performs the same way, except that it always starts from the beginning of the search object and will always find the first match if there is one.

> **Common Programming Error 14.3**
> Method matches (from class String, Pattern or Matcher) will return true only if the entire search object matches the regular expression. Methods find and lookingAt (from class Matcher) will return true if a portion of the search object matches the regular expression.

Line 21 uses Matcher method group, which returns the String from the search object that matches the search pattern. The String that's returned is the one that was last matched by a call to find or lookingAt. The output in Fig. 14.24 shows the two matches that were found in string1.

### 8 Java SE 8

As you'll see in Section 17.13, you can combine regular-expression processing with Java SE 8 lambdas and streams to implement powerful String- and file processing applications.

### 9 Java SE 9: New Matcher Methods

Java SE 9 adds several new Matcher method overloads—appendReplacement, appendTail, replaceAll, results and replaceFirst. Methods appendReplacement and appendTail simply replace StringBuilders rather than StringBuffers. Methods replaceAll, results and replaceFirst are meant for use with lambdas and streams. We'll show these three methods in Chapter 17.

## 14.8 Wrap-Up

In this chapter, you learned about more String methods for selecting portions of Strings and manipulating Strings. You learned about the Character class and some of the methods it declares to handle chars. The chapter also discussed the capabilities of the StringBuilder class for creating Strings. The end of the chapter discussed regular expressions, which provide a powerful capability to search and match portions of Strings that fit a particular pattern. In the next chapter, you’ll learn about file processing, including how persistent data is stored and retrieved.

## Summary

### Section 14.2 Fundamentals of Characters and Strings

- A character literal’s value (p. 617) is its integer value in Unicode (p. 617). Strings can include letters, digits and special characters such as +, -, *, / and $. A string in Java is an object of class String. String literals (p. 618) are written in a program in double quotes.

- String objects are immutable (p. 619)—after they’re created, their character contents cannot be changed.
- String method length (p. 619) returns the number of characters in a String.
- String method charAt (p. 619) returns the character at a specific position.
- String method regionMatches (p. 621) compares portions of two strings for equality.
- String method equals tests for equality. The method returns true if the contents of the Strings are equal, false otherwise. Method equals uses a lexicographical comparison (p. 623) for Strings.
- When primitive-type values are compared with ==, the result is true if both values are identical. When references are compared with ==, the result is true if both refer to the same object.
- Java treats all string literals with the same contents as a single String object.
- String method equalsIgnoreCase performs a case-insensitive string comparison.
- String method compareTo uses a lexicographical comparison and returns 0 if the Strings are equal, a negative number if the string that calls compareTo is less than the argument String and a positive number if the string that calls compareTo is greater than the argument String.
- String methods startsWith and endsWith (p. 624) determine whether a string starts with or ends with the specified characters, respectively.
- String method indexOf locates the first occurrence of a character or a substring in a string. String method lastIndexOf locates the last occurrence of a character or a substring in a string.
- String method substring copies and returns part of an existing string object.
- String method concat (p. 628) concatenates two string objects and returns a new string object.
- String method replace returns a new string object that replaces every occurrence in a String of its first character argument with its second character argument. An overloaded version of this method enables you to replace substrings rather than individual characters.
- String method toUpperCase (p. 630) returns a new string with uppercase letters in the positions where the original string had lowercase letters. String method toLowerCase (p. 630) returns a new string with lowercase letters in the positions where the original string had uppercase letters.
- String method trim (p. 630) returns a new string object in which all white-space characters (e.g., spaces, newlines and tabs) have been removed from the beginning and end of a string.
- String method toCharArray (p. 630) returns a char array containing a copy of the string's characters.
- String class static method valueOf returns its argument converted to a string.

### Section 14.4 Class StringBuilder

Class StringBuilder provides constructors that enable StringBuilders to be initialized with no characters and an initial capacity of 16 characters, with no characters and an initial capacity specified in the integer argument, or with a copy of the characters of the String argument and an initial capacity that's the number of characters in the String argument plus 16.

- StringBuilder method length (p. 633) returns the number of characters currently stored in a StringBuilder. StringBuilder method capacity (p. 633) returns the number of characters that can be stored in a StringBuilder without allocating more memory.
- StringBuilder method ensureCapacity (p. 633) ensures that a StringBuilder has at least the specified capacity. Method setLength increases or decreases the length of a StringBuilder.
- StringBuilder method charAt (p. 634) returns the character at the specified index. Method setCharAt (p. 634) sets the character at the specified position. StringBuilder method getChars (p. 634) copies characters in the StringBuilder into the character array passed as an argument.
- StringBuilder's overloaded append methods (p. 635) add primitive-type, character-array, String, Object or CharSequence values to the end of a StringBuilder.
- StringBuilder's overloaded insert (p. 637) methods insert primitive-type, character-array, String, Object or CharSequence values at any position in a StringBuilder.

### Section 14.5 Class Character

- Character method isDefined (p. 640) determines whether a character is in the Unicode character set.
- Character method isDigit (p. 640) determines whether a character is a defined Unicode digit.
- Character method isJavaIdentifierStart (p. 640) determines whether a character can be used as the first character of a Java identifier. Character method isJavaIdentifierPart (p. 640) determines whether a character can be used in an identifier.
- Character method isLetter (p. 640) determines whether a character is a letter. Character method isLetterOrDigit (p. 640) determines whether a character is a letter or a digit.
- Character method isLowerCase (p. 640) determines whether a character is a lowercase letter. Character method isUpperCase (p. 640) determines whether a character is an uppercase letter.
- Character method toLowerCase (p. 640) converts a character to its lowercase equivalent. Character method toUpperCase (p. 640) converts a character to its uppercase equivalent.
- Character method digit (p. 641) converts its character argument into an integer in the number system specified by its integer argument radix (p. 641). Character method forDigit (p. 641) converts its integer argument digit into a character in the number system specified by its integer argument radix.
- Character method charValue (p. 642) returns the char stored in a Character object. Character method toString returns a String representation of a Character.

### Section 14.6 Tokenizing Strings

- Class String's split method (p. 643) tokenizes a String based on the delimiter specified as an argument and returns an array of Strings containing the tokens (p. 643).
