# String Method equalsIgnoreCase

When sorting Strings, you might compare them for equality with method equalsIgnoreCase, which performs a case-insensitive comparison. Thus, "hello" and "HELLO" compare as equal. Line 31 uses String method equalsIgnoreCase to compare String s3—"happy Birthday"—for equality with String s4—"happy birthday". The result of this comparison is true because the comparison ignores case.

# String Method compareTo

Lines 39–48 use method compareTo to compare Strings. Class String implements interface Comparable that declares method compareTo. Line 40 compares String s1 to String s2. Method compareTo returns 0 if the Strings are equal, a negative number if the String that invokes compareTo is less than the String that's passed as an argument and a positive number if the String that invokes compareTo is greater than the String that's passed as an argument. Method compareTo uses a lexicographical comparison—it compares the numeric values of corresponding characters in each String.

# String Method regionMatches

The condition at line 51 uses a version of String method regionMatches to compare portions of two Strings for equality. The first argument to this version of the method is the starting index in the String that invokes the method. The second argument is a comparison String. The third argument is the starting index in the comparison String. The last argument is the number of characters to compare between the two Strings. The method returns true only if the specified number of characters are lexicographically equal.

Finally, the condition at line 60 uses a five-argument version of String method regionMatches to compare portions of two Strings for equality. When the first argument is true, the method ignores the case of the characters being compared. The remaining arguments are identical to those described for the four-argument regionMatches method.

# String Methods startsWith and endsWith

Figure 14.4 demonstrates String methods startsWith and endsWith. Method main creates array strings containing "started", "starting", "ended" and "ending". The remainder of method main consists of three for statements that test the elements of the array to determine whether they start with or end with a particular set of characters.

```
1 // Fig. 14.4: StringStartEnd.java
2 // String methods startsWith and endsWith.
3
4 public class StringStartEnd {
5 public static void main(String[] args) {
6 String[] strings = {"started", "starting", "ended", "ending"};
7
8 // test method startsWith
9 for (String string : strings) {
10 if (string.startsWith("st")) {
11 System.out.printf("%s\n starts with \"st\"%n", string);
12 }
13 }
```