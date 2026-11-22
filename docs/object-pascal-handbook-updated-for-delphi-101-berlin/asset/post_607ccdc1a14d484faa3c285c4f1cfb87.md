
- Checking if it is lowercase or uppercase (IsLower and IsUpper) or converting it (ToLower and ToUpper).
- Verifying if it is part of a UTF-16 surrogate pair (IsSurrogate, IsLowSurrogate, and IsHighSurrogate) and convert surrogate pairs in various ways.
- Converting it to and from UTF32 (ConvertFromUtf32 and ConvertToUtf32) and UCS4Char type (ToUCS4Char).
- Checking if it is part of a given list of characters (IsInArray).

Notice that some of these operations can be applied to the type as a whole, rather than to a specific variable. In that case you have to call them using the Char type as prefix, as in the second code snippet below.

To experiment a bit with these operations on Unicode characters, I've created an application project called CharTest. One of the examples of this demo is the effect of calling uppercase and lowercase operations on Unicode elements. In fact, the classic UpCase function of the RTL works only for the base 26 English language characters of the ANSI representation, while it fails some Unicode character that do have a specific uppercase representations (not all alphabets have the concept of uppercase, so this is not a universal notion).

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
  ShowBool (str1.chars[1].IsPunctuation);
  ShowBool (str1.chars[2].IsWhitespace);
  ShowBool (str1.chars[3].IsControl);
  ShowBool (str1.chars[4].IsSurrogate);
end;
```

The display function used in this case is an adapted version:

```
procedure TForm1.ShowBool(value: Boolean);
begin
  Show(BoolToStr (value, True));
end;
```

note Unicode code point $1D1E is musical symbol G clef.

## Unicode Character Literals

We have seen in several examples that you can assign an individual character literal or a string literal to a variable of the string type. In general using the numeric representation of a character with the # prefix is quite simple. There are some exceptions, though. For backwards compatibility, plain character literals are converted depending on their context. Take the following simple assignment of the numerical value 128, which probably indicates the use of the Euro currency symbol (€):

```
var
  str1: string;
begin
  str1 := #$80;
```

This code is not Unicode compliant, as the code point for that symbol is 8364. The value, in fact, doesn't come from the official ISO codepages but was a specific Microsoft implementation for Windows. To make it easier to move existing code to Unicode, the Object Pascal compiler can treat 2-digit string literals as ANSI characters (which might depend on your actual code page). Surprisingly enough if you take that value, convert it to a Char, and display it again... the numerical representation will change to the correct one. So by executing the statement:

```
Show (str1 + ' - ' + IntToStr (ord (str1[1])));
```

I'll get the output:

```
€ - 8364
```

Given you might prefer fully migrating your code and getting rid of older ANSI-based literal values, you can change the compiler behavior by using the special directive $HIGHCHARUNICODE. This directive determines how literal values between #$80 and #$FF are treated by the compiler. What I discussed earlier is the effect of the default option (OFF). If you turn it on, the same program will produce this output:

```
- 128
```

The number is interpreted as an actual Unicode code point and the output will contain a non-printable control character. Another option to express that specific code point (or any Unicode code point below #$FFFF) is to use the four-digits notation:

```
str1 := #$0080;
```

This is not interpreted as the Euro currency symbol regardless of the setting of the $HIGHCHARUNICODE directive.

> note The code above and the matching demo work only for a US or Western European locale. With other locales the characters between 128 and 255 are interpreted differently.

What is nice is that you can use the four digits notation to express far eastern characters, like the following two Japanese characters:

```
str1 := #$3042#$3044;
Show (str1 + ' - ' + IntToStr (Ord (str1.Chars[0])) + ' - ' + IntToStr (Ord (str1.Chars[1])));
```

displayed as (along with their Integer representation):

```
あい - 12354 - 12356
```

> note あい translates to "meeting" according to BabelFish, but I'm not 100% sure where I originally found it, and given I don't know Japanese this might well be wrong.

You can also use literal elements over #$FFFF that will be converted to the proper surrogate pair.

## The String Data Type

The string data type in Object Pascal is way more sophisticated than a simple array of characters, and has features that go well beyond what most programming languages do with similar data types. In this section I'll introduce the key concepts behind this data type, and in coming sections we'll explore some of these features in more details.

In the following bullet list I've captured the key concepts for understanding how strings work in the language (remember, you can use string without knowing much of this, as the internal behavior is very transparent):

- Data for the string type is **dynamically allocated** on the heap. A string variable is just a reference to the actual data. Note that you have to worry much about this, as the compiler handles this transparently. Like for a dynamic array, as you declare a new string, this is empty.

- While you can assign data to a string in many ways, you can also **allocate a specific memory area calling the SetLength function**. The parameter is the number of characters (of 2 bytes each), the string should be able to have. When you extend a string, the existing data is preserved (but it might be moved to a new physical memory location). When you reduce the size, some of the content will likely be lost. Setting the length of a string is seldom necessary. The only common case is when you need to pass a string buffer to an operating system function for the given platform.

- If you want to **increase the size** of a string in memory (by concatenating it with another string) but there is something else in the adjacent memory, then the string cannot grow in the same memory location, and a full copy of the string must therefore be made in another location.

- To clear a string you don't operate on the reference itself, but can simply set it to an empty string, that is ''. Or you can use the Empty constant, which corresponds to that value.

- According to the rules of Object Pascal, the **length of a string** (which you can obtain by calling Length) is the number of valid elements, not the number of allocated elements. Differently from C, which has the concept of a string terminator (#0), all versions of Pascal since the early days tend to favor the use of a specific memory area (part of the string) where the actual length information is stored. At times, however, you'll find strings that also have the terminator.

- Object Pascal strings use a **reference-counting** mechanism, which keeps track of how many string variables are referring to a given string in memory. Reference counting will free the memory when a string isn't used anymore—that is, when there are no more string variables referring to the data... and the reference count reaches zero.

- Strings use a **copy-on-write** technique, which is highly efficient. When you assign a string to another or pass one to a string parameter, no data is copied and the reference count is increased. However, if you do change the content of one of the references, the system will first make a copy and then alter only that copy, with the other references remaining unchanged.
