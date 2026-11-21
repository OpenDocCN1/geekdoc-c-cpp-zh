# Code that uses an index to access a character in a string

```
String^ chars = "abcdefg";
wchar_t a = chars[0];     // 'a'
wchar_t b = chars[1];     // 'b'
```

# Code that uses a for loop to access each character in the string

```
String^ charsAndSpaces = "";
for (int i = 0; i < chars->Length; i++)
    charsAndSpaces += chars[i] + " ";
MessageBox::Show(charsAndSpaces, "String Test");
```

# The message box that's displayed

![](bbox=[0.12, 0.27, 0.3, 0.37])

# Code that uses a for each loop to access each character in the string

```
String^ charsAndSpaces = "";
for each (wchar_t c in chars)
    charsAndSpaces += c + " ";
MessageBox::Show(charsAndSpaces, "String Test");
```

# Code that uses the StartsWith And EndsWith methods

```
bool startsWithABC = chars->StartsWith("abc"); // true
bool endsWithABC = chars->EndsWith("abc");     // false
```

# Code that uses the IndexOf method

```
String^ companyName = "Mike Murach and Associates";
int index1 = companyName->IndexOf(" ");    // 4
int index2 = companyName->IndexOf("i");    // 4
int index3 = companyName->IndexOf("Inc."); // -1
int index4 = companyName->LastIndexOf(" "); // 15
```

# Code that uses the Remove, Insert, and Replace methods

```
companyName = companyName->Remove(0, index1 + 1);
companyName = companyName->Insert(companyName->Length, " , Inc.");
companyName = companyName->Replace("and", "And"); // Murach And Associates, Inc.
```

# Code that uses the Substring, ToUpper, and ToLower methods

```
String^ firstName = "anne";
String^ firstLetter = firstName->Substring(0, 1)->ToUpper();
String^ otherLetters = firstName->Substring(1)->ToLower();
firstName = firstletter + otherLetters; // Anne
```

# Code that copies one string to another string

```
String^ s1 = "abc";
String^ s2 = s1;    // this copies the value stored in s1 to s2
s2 = "def";    // this doesn't change the value stored in s1
```