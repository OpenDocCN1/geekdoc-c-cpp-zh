Line 41 tests whether string3 and string4 are equal to illustrate that comparisons are indeed case sensitive. Here, static method Equals is used to compare the values of two strings. "Happy Birthday" does not equal "happy birthday", so the condition fails, and the message "string3 does not equal string4" is output (line 47).

Lines 51–60 use string method CompareTo to compare strings. The method returns 0 if the strings are equal, a negative value if the string that invokes CompareTo is less than the string that's passed as an argument and a positive value if the string that invokes CompareTo is greater than the string that's passed as an argument.

Notice that CompareTo considers string3 to be greater than string4. The only difference between these two strings is that string3 contains two uppercase letters in positions where string4 contains lowercase letters. The method uses sorting rules that are case and culture sensitive.

# Determining Whether a String Begins or Ends with a Specified String

Figure 16.4 tests whether a string begins or ends with a given string. Method StartsWith determines whether a string starts with the string passed to the method as an argument. Method EndsWith determines whether a string ends with the string passed to the method as an argument.

```
// Fig. 16.4: StringStartEnd.cs
// Demonstrating StartsWith and EndsWith methods.
using System;

class StringStartEnd
{
   static void Main()
   {
      string[] strings = { "started", "starting", "ended", "ending" };

      // test every string to see if it starts with "st"
      foreach (var element in strings)
      {
         if (element.StartsWith("st"))
         Console.WriteLine("\"{0}\" starts with \"st\"", element);
      }

      Console.WriteLine();

      // test every string to see if it ends with "ed"
      foreach (var element in strings)
      {
         if (element.EndsWith("ed"))
         Console.WriteLine("\"{0}\" ends with \"ed\"", element);
      }
   }
}
```