**note** The ToUpper operation of the Char type helper is fully Unicode enabled. This means that if you pass an accented letter like ú the result will be Ú. Some of the traditional RTL functions are not so smart and work only for plain ASCII characters.

# # Char as an Ordinal Type

The Char data type is quite large, but it is still an ordinal type, so you can use Inc and dec functions on it (to get to the next or previous character or move ahead by a given number of elements, as we have seen in the section “Standard Ordinal Types Routines”) and write for loops with a Char counter (more on for loops in the next chapter).

Here is a simple fragment used to display a few characters, obtained by increasing the value from a starting point:

```
var
  ch: Char;
  str1: string;
begin
  ch := 'a';
  Show (ch);
  Inc (ch, 100);
  Show (ch);

  str1 := '';
  for ch := #32 to #1024 do
    str1 := str1 + ch;
  Show (str1)
```

The for loop of the CharTest application project adds a lot of text to the string, making the output is quite long. It starts with the following lines of text:

```
A
a
!"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\\]^_`abc
defghijklmnopqrstuvwxyz{|}~
// few more lines omitted...
```

# # Converting with Chr

We have seen that there is an Ord function that returns the numeric value (or Unicode code point) of a character. There is also an opposite function you can to get the character corresponding to a code point, that is the Chr special function.