string index range

**Caution**
Attempting to access characters in a string s out of bounds is a common programming error. To avoid it, make sure that you do not use an index beyond s.length() - 1. For example, s.at(s.length()) or s[s.length()] would cause an error.

# ## 4.8.2 Concatenating Strings

string concatenation

C++ provides the + operator for concatenating two strings. The statement shown below, for example, concatenates strings s1 and s2 into s3:

```
```
string s3 = s1 + s2;
```
```

The augmented += operator can also be used for string concatenation. For example, the following code appends the string "and programming is fun" with the string "Welcome to C++" in message.

```
```
message += " and programming is fun";
```
```

Therefore, the new message is "Welcome to C++ and programming is fun". You can also concatenate a character with a string. For example,

```
```
string s = "ABC";
s += 'D';
```
```

Therefore, the new s is "ABCD".

**Caution**
It is illegal to concatenate two string literals. For example, the following code is incorrect:
string cites = "London" + "Paris";
However, the following code is correct, because it first concatenates string s with "London" and then the new string is concatenated with "Paris":
string s = "New York";
string cites = s + "London" + "Paris";

# ## 4.8.3 Comparing Strings

You can use the relational operators ==, !=, <, <=, >, >= to compare two strings. This is done by comparing their corresponding characters one by one from left to right. For example,

```
```
string s1 = "ABC";
string s2 = "ABE";
cout << (s1 == s2) << endl; // Displays 0 (means false)
cout << (s1 != s2) << endl; // Displays 1 (means true)
cout << (s1 < s2) << endl; // Displays 0 (means false)
cout << (s1 > s2) << endl; // Displays 1 (means true)
cout << (s1 <= s2) << endl; // Displays 1 (means true)
cout << (s1 >= s2) << endl; // Displays 1 (means true)
```
```

Consider evaluating s1 > s2. The first two characters (A versus A) from s1 and s2 are compared. Because they are equal, the second two characters (B versus B) are compared. Because they are also equal, the third two characters (C versus E) are compared. Since the character C is less than E, the comparison returns 0.