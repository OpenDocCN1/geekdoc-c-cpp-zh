+   - Checking if it is lowercase or uppercase (IsLower and IsUpper) or converting it (ToLower and ToUpper).
+   - Verifying if it is part of a UTF-16 surrogate pair (IsSurrogate, IsLowSurrogate, and IsHighSurrogate) and convert surrogate pairs in various ways.
+   - Converting it to and from UTF32 (ConvertFromUtf32 and ConvertToUtf32) and UCS4Char type (ToUCS4Char).
+   - Checking if it is part of a given list of characters (IsInArray).

Notice that some of these operations can be applied to the type as a whole, rather than to a specific variable. In that can you have to call them using the Char type as prefix, as in the second code snippet below.

To experiment a bit with these operations on Unicode characters, I've create an application project called CharTest. One of the examples of this demo is the effect of calling uppercase and lowercase operations on Unicode elements. In fact, the classic UpCase function of the RTL works only for the base 26 English language characters of the ANSI representation, while it fails some Unicode character that do have a specific uppercase representations (not all alphabets have the concept of uppercase, so this is not a universal notion).

To test this scenario, in the CharTest application project I've added the following snippet that tries to convert an accented letter to uppercase:

```
var
  ch1: Char;
begin
  ch1 := 'ù';
  Show ('uCase ù: ' + UpCase(ch1));
  Show ('ToUpper ù: ' + ch1.ToUpper);
```

The traditional upcase call won't convert the latin accented character, while the ToUpper function works properly:

```
UpCase ù: ù
ToUpper ù: Ù
```

There are many Unicode-related features in the Char type helper, like those highlighted in the code below, which defines a string as including also a character outside of the BMP (the first 64K of Unicode code points). The code snippet, also part of the CharTest application project, has a few tests on the various elements of the string, all returning True:

```
var
  str1: string;
begin
  str1 := '1.' + #9 + Char.ConvertFromUtf32 (128) +
    Char.ConvertFromUtf32($01D1E);
  ShowBool (str1.Chars[0].IsNumber);
```