```
31 Console.WriteLine();
32 }
33 }
```

```
"started" starts with "st"
"starting" starts with "st"
"started" ends with "ed"
"ended" ends with "ed"
```

# Fig. 16.4 | Demonstrating StartsWith and EndsWith methods. (Part 2 of 2.)

Line 9 defines an array of strings, which contains "started", "starting", "ended" and "ending". Line 14 uses method StartsWith, which takes a string argument. The condition in the if statement determines whether the current element starts with the characters "st". If so, the method returns true, and the element is displayed along with a message. Line 25 uses method EndsWith to determine whether the current element ends with the characters "ed". If so, the method returns true, and the element is displayed along with a message.

# 16.6 Locating Characters and Substrings in strings

In many apps, it's necessary to search for a character or set of characters in a string. For example, a programmer creating a word processor would want to provide capabilities for searching through documents. Figure 16.5 demonstrates some versions of string methods IndexOf, IndexOfAny, LastIndexOf and LastIndexOfAny, which search for a specific character or substring in a string. We perform all searches in this example on the string letters (line 9).

```
1 // Fig. 16.5: StringIndexMethods.cs
2 // Searching for characters and substrings in strings.
3
4 using System;
5
6 class IndexMethods
7 {
8 static void Main()
9 {
10 var letters = "abcdefghijklmabcdefghijklm";
11 char[] searchLetters = { 'c', 'a', 's' };
12
13 // test IndexOf to locate a character in a string
14 Console.WriteLine($"First 'c' is located at index " +
15 letters.IndexOf('c'));
16 Console.WriteLine($"First 'a' starting at 1 is located at index " +
17 letters.IndexOf('a', 1));
18 Console.WriteLine($"First 's' in the 5 positions starting at 3 " +
19 $"is located at index " + letters.IndexOf('s', 3, 5));
```

# Fig. 16.5 | Searching for characters and substrings in strings. (Part 1 of 3.)