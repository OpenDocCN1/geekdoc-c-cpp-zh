```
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

note Unicode code point $1D1Ei is musical symbol G clef.

# Unicode Character Literals

We have seen in several examples that you can assign an individual character literal or a string literal to a variable of the string type. In general using the numeric representation of a character with the # prefix is quite simple. There are some exceptions, though. For backwards compatibility, plain character literals are converted depending on their context. Take the following simple assignment of the numerical value 128, which probably indicates the use of the Euro currency symbol (€):

```
var
  str1: string;
begin
  str1 := #$80;
```

This code is not Unicode compliant, as the code point for that symbol is 8364. The value, in fact, doesn't come from the official ISO codepages but was a specific Microsoft implementation for Windows. To make it easier to move existing code to Unicode, the Object Pascal compiler can treat 2-digit string literals as ANSI characters (which might depend on your actual code page). Surprisingly enough if you take that value, convert it to a Char, and display it again... the numerical representation will change to the correct one. So by executing the statement:

```
| Show (str1 + ' - ' + IntToStr (ord (str1[1])));
```

I'll get the output:

```
| € - 8364
```

Given you might prefer fully migrating your code and getting rid of older ANSI-based literal values, you can change the compiler behavior by using the special directive $HIGHCHARUNICODE. This directive determines how literal values between #$80 and #$FF are treated by the compiler. What I discussed earlier is the effect of