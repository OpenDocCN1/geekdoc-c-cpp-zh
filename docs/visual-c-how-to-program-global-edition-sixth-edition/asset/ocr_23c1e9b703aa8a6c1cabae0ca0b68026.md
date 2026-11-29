```
Console.WriteLine("string3 equals string4");
}
else
{
Console.WriteLine("string3 does not equal string4");
}
}
// test CompareTo
Console.WriteLine(
$"\nstring1.CompareTo(string2) is {string1.CompareTo(string2)}");
Console.WriteLine(
$"string2.CompareTo(string1) is {string2.CompareTo(string1)}");
Console.WriteLine(
$"string1.CompareTo(string1) is {string1.CompareTo(string1)}");
Console.WriteLine(
$"string1.CompareTo(string3) is {string1.CompareTo(string3)}");
Console.WriteLine(
$"string3.CompareTo(string4) is {string3.CompareTo(string4)}");
Console.WriteLine(
$"string4.CompareTo(string3) is {string4.CompareTo(string3)}");
}
```

```
string1 = "hello"
string2 = "good bye"
string3 = "Happy Birthday"
string4 = "happy birthday"

string1 equals "hello"
string3 does not equal string4

string1.CompareTo(string2) is 1
string2.CompareTo(string1) is -1
string3.CompareTo(string1) is 0
string1.CompareTo(string3) is 1
string4.CompareTo(string3) is -1
```

# Fig. 16.3 | Comparing strings. (Part 2 of 2).

The condition in line 21 uses string method Equals to compare string1 and literal string "hello" (the argument) to determine whether they're equal. Method Equals (inherited from object and overridden in string) tests two strings for equality (i.e., checks whether the strings have identical contents). The method returns true if the objects are equal and false otherwise. In this case, the condition returns true, because string1 references string literal object "hello". Method Equals uses word sorting rules that do not depend on your system's currently selected culture. Comparing "hello" with "HELLO" would return false, because the lowercase letters are different from the corresponding uppercase letters.

The condition in line 31 uses class string's overloaded equality operator (==) to compare string1 and the literal string "hello" for equality. In C#, the equality operator also compares the contents of two strings. Thus, the condition in the if statement evaluates to true, because the values of string1 and "hello" are equal.