A string is an object of class String. String literals (stored in memory as String objects) are written as a sequence of characters in double quotation marks, as in:

```
"John Q. Doe" (a name)
"9999 Main Street" (a street address)
"Waltham, Massachusetts" (a city and state)
"(201) 555-1212" (a telephone number)
```

A string may be assigned to a String reference. The declaration

```
String color = "blue";
```

initializes String variable color to refer to a String object that contains the string "blue".

Performance Tip 16.1 To conserve memory, Java treats all string literals with the same contents as a single String object that has many references to it.

# 16.3 Class String

Class String is used to represent strings in Java. The next several subsections cover many of class String's capabilities.

# 16.3.1 String Constructors

Class String provides constructors for initializing String objects in a variety of ways. Four of the constructors are demonstrated in the main method of Fig. 16.1.

Line 12 instantiates a new String using class String's no-argument constructor and assigns its reference to s1. The new String object contains no characters (i.e., the empty

```
// Fig. 16.1: StringConstructors.java
// String class constructors.

public class StringConstructors
{
   public static void main( String[] args )
   {
      char[] charArray = { 'b', 'i', 'r', 't', 'h', ' ', 'd', 'a', 'y' };
      String s = new String( "hello" );

      // use String constructors
      String s1 = new String();
      String s2 = new String( s );
      String s3 = new String( charArray );
      String s4 = new String( charArray, 6, 3 );

      System.out.printf(
         "s1 =%ns2 =%ns3 =%ns4 =%s%n%n",
         s1, s2, s3, s4 ); // display strings
   } // end main
} // end class StringConstructors
```

Fig. 16.1 | String class constructors. (Part 1 of 2).