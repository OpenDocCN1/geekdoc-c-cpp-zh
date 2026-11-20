Line 20 uses String method toLowerCase to return a new String object with lowercase letters where corresponding uppercase letters exist in s2. The original String remains unchanged. If there are no characters in the original String to convert, toLowerCase returns the original String.

Line 23 uses String method trim to generate a new String object that removes all white-space characters that appear at the beginning and/or end of the String on which trim operates. The method returns a new String object containing the String without leading or trailing white space. The original String remains unchanged. If there are no whitespace characters at the beginning and/or end, trim returns the original String.

Line 26 uses String method toCharArray to create a new character array containing a copy of the characters in s1. Lines 29–30 output each char in the array.

# 16.3.8 String Method valueOf

As we've seen, every object in Java has a toString method that enables a program to obtain the object's string representation. Unfortunately, this technique cannot be used with primitive types because they do not have methods. Class String provides static methods that take an argument of any type and convert it to a String object. Figure 16.9 demonstrates the String class valueOf methods.

The expression String.valueOf(charArray) at line 18 uses the character array charArray to create a new String object. The expression String.valueOf(charArray, 3, 3) at line 20 uses a portion of the character array charArray to create a new String object. The second argument specifies the starting index from which the characters are used. The third argument specifies the number of characters to be used.

```
// Fig. 16.9: StringValueOf.java
// String valueOf methods.

public class StringValueOf
{
   public static void main( String[] args )
   {
      char[] charArray = { 'a', 'b', 'c', 'd', 'e', 'f' };
      boolean booleanValue = true;
      char characterValue = 'Z';
      int integerValue = 7;
      long longValue = 10000000000L; // L suffix indicates long
      float floatValue = 2.5f; // f indicates that 2.5 is a float
      double doubleValue = 33.333; // no suffix, double is default
      Object objectRef = "hello"; // assign string to an Object reference

      System.out.printf(
         "char array = %s\n", String.valueOf( charArray ) );
      System.out.printf( "part of char array = %s\n",
         String.valueOf( charArray, 3, 3 ) );
      System.out.printf( "%s\n",
         String.valueOf( booleanValue ) );
      System.out.printf( "%s\n", String.valueOf( characterValue ) );
   }
}
```