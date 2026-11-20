```
System.out.printf(
   "s1 = %s\ns2 = %s\ns3 = %s\ns4 = %s\n", s1, s2, s3, s4);
}
}
```

```
s1 = hello
s2 = hello
s3 = birth day
s4 = day
```

# Fig. 14.1 | String class constructors. (Part 2 of 2.)

Line 10 instantiates a new String using class String's no-argument constructor and assigns its reference to s1. The new String object contains no characters (i.e., the empty string, which can also be represented as "") and has a length of 0. Line 11 instantiates a new String object using class String's constructor that takes a String object as an argument and assigns its reference to s2. The new String object contains the same sequence of characters as the String object s that's passed as an argument to the constructor.

> **Performance Tip 14.3**
> It's not necessary to copy an existing String object. String objects are immutable, because class String does not provide methods that allow the contents of a String object to be modified after it is created. In fact, it's rarely necessary to call String constructors.

Line 12 instantiates a new String object and assigns its reference to s3 using class String's constructor that takes a char array as an argument. The new String object contains a copy of the characters in the array.

Line 13 instantiates a new String object and assigns its reference to s4 using class String's constructor that takes a char array and two integers as arguments. The second argument specifies the starting position (the offset) from which characters in the array are accessed. Remember that the first character is at position 0. The third argument specifies the number of characters (the count) to access in the array. The new String object is formed from the accessed characters. If the offset or the count specified as an argument results in accessing an element outside the bounds of the character array, a StringIndexOutOfBoundsException is thrown.

# 14.3.2 String Methods length, charAt and getChars

String methods length, charAt and getChars return the length of a String, obtain the character at a specific location in a String and retrieve a set of characters from a String as a char array, respectively. Figure 14.2 demonstrates each of these methods.

```
// Fig. 14.2: StringMiscellaneous.java
// This application demonstrates the length, charAt and getChars
// methods of the String class.
```