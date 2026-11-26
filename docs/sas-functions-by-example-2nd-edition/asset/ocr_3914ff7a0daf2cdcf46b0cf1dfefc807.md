# Function: RANK

Purpose: To obtain the relative position of the ASCII (or EBCDIC) characters. This can be useful if you want to associate each character with a number so that an ARRAY subscript can point to a specific character.

Syntax: RANK(letter)

letter can be a string literal or a SAS character variable. If the literal or variable contains more than one character, the RANK function returns the collating sequence of the first character in the string.

# Examples

For these examples, STRING1 = "A" and STRING2 = "XYZ".

| Function | Returns |
|---|---|
| RANK(STRING1) | 65 |
| RANK(STRING2) | 88 |
| RANK("X") | 88 |
| RANK("a") | 97 |

# Program 1.60: Using the collating sequence to convert plain text to Morse Code

```
***Primary function: RANK
***Other functions: LENGTHN, UPCASE, SUBSTR;

title "Morse Code Conversion Using the RANK Function";
data _null_;
   array Do_dash[26] $ 4 temporary_
   ('.-','-...','-.-.','-..','.','..-.','--.','....',
   '..','.---','-.-','.-..','--','-.','---','.--.',
   '--.-','.-.','...','-','..-','...-','.--','-..-',
   '-.--','--..');

   input @1 String $80.;
   file print;
   do i = 1 to lengthn(String);
      Letter = upcase(substr(String,i,1));
      if missing(Letter) then put letter @;
      else do;
         Num = rank(Letter) - 64;
```