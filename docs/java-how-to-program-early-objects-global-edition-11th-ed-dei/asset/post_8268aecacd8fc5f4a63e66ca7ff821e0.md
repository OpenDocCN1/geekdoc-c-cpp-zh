
```
Substring from index 20 to end is "hijklm"
Substring from index 3 up to, but not including, 6 is "def"
```

Fig. 14.6 | String class substring methods. (Part 2 of 2.)

The expression letters.substring(20) at line 10 uses the substring method that takes one integer argument. The argument specifies the starting index in the original String letters from which characters are to be copied. The substring returned contains a copy of the characters from the starting index to the end of the string. Specifying an index outside the bounds of the String causes a StringIndexOutOfBoundsException.

Line 13 uses the substring method that takes two integer arguments—the starting index from which to copy characters in the original String and the index one beyond the last character to copy (i.e., copy up to, but not including, that index in the String). The substring returned contains a copy of the specified characters from the original String. An index outside the bounds of the String causes a StringIndexOutOfBoundsException.

## 14.3.6 Concatenating Strings

String method concat (Fig. 14.7) concatenates two String objects (similar to using the + operator) and returns a new String object containing the characters from both original Strings. The expression s1.concat(s2) at line 11 forms a String by appending the characters in s2 to those in s1. The original Strings to which s1 and s2 refer are not modified.

Fig. 14.7: StringConcatenation.java

```
// Fig. 14.7: StringConcatenation.java
// String method concat.
public class StringConcatenation {
   public static void main(String[] args) {
      String s1 = "Happy";
      String s2 = "Birthday";
      System.out.printf("s1 = %s\ns2 = %s\n", s1, s2);
      System.out.printf("Result of s1.concat(s2) = %s\n", s1.concat(s2));
      System.out.printf("s1 after concatenation = %s\n", s1);
   }
}
```

```
s1 = Happy
s2 = Birthday
Result of s1.concat(s2) = Happy Birthday
s1 after concatenation = Happy
```

Fig. 14.7 | String method concat.

## 14.3.7 Miscellaneous String Methods

Class String provides several methods that return Strings or character arrays containing modified copies of an original String's contents. These methods—none of which modify the String on which they're called—are demonstrated in Fig. 14.8.

```
// Fig. 14.8: StringMiscellaneous2.java
// String methods replace, toLowerCase, toUpperCase, trim and toCharArray.

public class StringMiscellaneous2 {
   public static void main(String[] args) {
      String s1 = "hello";
      String s2 = "GOODBYE";
      String s3 = "   spaces   ";

      System.out.printf("s1 = %s%n s2 = %s%n s3 = %s%n%n", s1, s2, s3);

      // test method replace
      System.out.printf("Replace ' ' with 'L' in s1: %s%n%n", s1.replace(' ', 'L'));

      // test toLowerCase and toUpperCase
      System.out.printf("s1.toUpperCase() = %s%n", s1.toUpperCase());
      System.out.printf("s2.toLowerCase() = %s%n%n", s2.toLowerCase());

      // test trim method
      System.out.printf("s3 after trim = \"%s\"%n%n", s3.trim());

      // test toCharArray method
      char[] charArray = s1.toCharArray();
      System.out.print("s1 as a character array = ");

      for (char character : charArray) {
         System.out.print(character);
      }

      System.out.println();
   }
}
```

```
s1 = hello
s2 = GOODBYE
s3 = spaces
Replace ' ' with 'L' in s1: hello
s1.toUpperCase() = HELLO
s2.toLowerCase() = goodbye
s3 after trim = "spaces"
s1 as a character array = hello
```

Fig. 14.8 | String methods replace, toLowerCase, toUpperCase, trim and toCharArray.

Line 14 uses String method replace to return a new String object in which every occurrence in s1 of character 'l' (lowercase L) is replaced with character 'L'. Method replace leaves the original String unchanged. If there are no occurrences of the first argument in the String, method replace returns the original String. An overloaded version of method replace enables you to replace substrings rather than individual characters.

Line 17 uses String method toUpperCase to generate a new String with uppercase letters where corresponding lowercase letters exist in s1. The method returns a new String object containing the converted String and leaves the original String unchanged. If there are no characters to convert, method toUpperCase returns the original String.

Line 18 uses String method toLowerCase to return a new String with lowercase letters where corresponding uppercase letters exist in s2. The original String remains unchanged. If there are no characters in the original String to convert, toLowerCase returns the original String.

Line 21 uses String method trim to generate a new String object that removes all white-space characters that appear at the beginning and/or end of the String on which trim operates. The method returns a new String object containing the String without leading or trailing white space. The original String remains unchanged. If there are no white-space characters at the beginning and end, trim returns the original String.

Line 24 uses String method toCharArray to create a new character array containing a copy of the characters in s1. Lines 27–29 output each char in the array.

## 14.3.8 String Method valueOf

As we’ve seen, every object in Java has a toString method that enables a program to obtain the object’s string representation. Unfortunately, this technique cannot be used with primitive types because they do not have methods. Class String provides static methods that take an argument of any type and convert it to a String object. Figure 14.9 demonstrates the String class valueOf methods.

```
// Fig. 14.9: StringValueOf.java
// String valueOf methods.

public class StringValueOf {
   public static void main(String[] args) {
      char[] charArray = { 'a', 'b', 'c', 'd', 'e', 'f' };
      boolean booleanValue = true;
      char characterValue = 'Z';
      int integerValue = 7;
      long longValue = 10000000000L; // L suffix indicates long
      float floatValue = 2.5f; // f indicates that 2.5 is a float
      double doubleValue = 33.333; // no suffix, double is default
      Object objectRef = "hello"; // assign string to an Object reference

      System.out.printf(
         "char array = %s%n", String.valueOf(charArray));
      System.out.printf("part of char array = %s%n",
         String.valueOf(charArray, 3, 3));
      System.out.printf(
         "boolean = %s%n", String.valueOf(booleanValue));
      System.out.printf(
         "char = %s%n", String.valueOf(characterValue));
      System.out.printf("int = %s%n", String.valueOf(integerValue));
      System.out.printf("long = %s%n", String.valueOf(longValue));
      System.out.printf("float = %s%n", String.valueOf(floatValue));
      System.out.printf(
         "double = %s%n", String.valueOf(doubleValue));
      System.out.printf("object = %s",
         String.valueOf(objectRef));
   }
}
```

```
char array = abcdef
part of char array = def
boolean = true
char = Z
int = 7
long = 10000000000
float = 2.5
double = 33.333
object = hello
```

Fig. 14.9 | String valueOf methods. (Part 2 of 2.)

The expression `String.valueOf(charArray)` at line 16 uses the character array charArray to create a new String object. The expression `String.valueOf(charArray, 3, 3)` at line 18 uses a portion of the character array charArray to create a new String object. The second argument specifies the starting index from which the characters are used. The third argument specifies the number of characters to be used.

There are seven other versions of method valueOf, which take arguments of type boolean, char, int, long, float, double and Object, respectively. These are demonstrated in lines 19–28. The version of valueOf that takes an Object as an argument can do so because all Objects can be converted to Strings with method toString.

[Note: Lines 10-11 use literal values 10000000000 and 2.5f as the initial values of longValue and floatValue, respectively. By default, Java treats integer literals as type int and floating-point literals as type double. Appending the letter L to the literal 10000000000 and appending the letter f to the literal 2.5 indicates to the compiler that 10000000000 should be treated as a long and 2.5 as a float. An uppercase L or lowercase l can be used to denote a variable of type long and an uppercase F or lowercase f can be used to denote a variable of type float.]

## 14.4 Class StringBuilder

We now discuss the features of class StringBuilder for creating and manipulating dynamic string information—that is, modifiable strings. Every StringBuilder is capable of storing a number of characters specified by its capacity. If a StringBuilder’s capacity is exceeded, the capacity expands to accommodate the additional characters.
