```
String string1 = "Jane's Birthday is 05-12-75\n" +
   "Dave's Birthday is 11-04-68\n" +
   "John's Birthday is 04-28-73\n" +
   "Joe's Birthday is 12-17-77";

// match regular expression to string and print matches

Matcher matcher = expression.matcher( string1 );

while ( matcher.find() )
   System.out.println( matcher.group() );
} // end main
} // end class RegexMatches
```

> Jane's Birthday is 05-12-75
> Joe's Birthday is 12-17-77

# Fig. 16.24 | Classes Pattern and Matcher. (Part 2 of 2).

Line 20 creates the Matcher object for the compiled regular expression and the matching sequence (string1). Lines 22–23 use a while loop to iterate through the String. Line 22 uses Matcher method find to attempt to match a piece of the search object to the search pattern. Each call to this method starts at the point where the last call ended, so multiple matches can be found. Matcher method lookingAt performs the same way, except that it always starts from the beginning of the search object and will always find the first match if there is one.

> **Common Programming Error 16.5**
> Method matches (from class String, Pattern or Matcher) will return true only if the entire search object matches the regular expression. Methods find and lookingAt (from class Matcher) will return true if a portion of the search object matches the regular expression.

Line 23 uses Matcher method group, which returns the String from the search object that matches the search pattern. The String that's returned is the one that was last matched by a call to find or lookingAt. The output in Fig. 16.24 shows the two matches that were found in string1.

For more information on regular expressions, visit our Regular Expressions Resource Center at www.deitel.com/regularexpressions/.

# 16.8 Wrap-Up

In this chapter, you learned about more String methods for selecting portions of Strings and manipulating Strings. You learned about the Character class and some of the methods it declares to handle chars. The chapter also discussed the capabilities of the StringBuilder class for creating Strings. The end of the chapter discussed regular expressions, which provide a powerful capability to search and match portions of Strings that fit a particular pattern. In the next chapter, you'll learn about file processing, including how persistent data is stored and and retrieved.