In the substring (1:F2), the colon separates the index value, 1, that identifies the argument to be selected from the format specification that follows, F2. The F in the format specification indicates that the output should be in the form “dddd.dd . .” (where d represents a digit) and the 2 indicates that you want to have two decimal places after the point. The output produced by the statement will be:

> There are 25 packages weighing 7.50 pounds.

In general, you can write the format specification in the form (n,w : Axx) where the n is an index value selecting the argument following the format string, w is an optional field width specification, the A is a single letter specifying how the value should be formatted, and the xx is an optional one or two digits specifying the precision for the value. The field-width specification is a signed integer. The value will be right-justified in the field if w is positive and left-justified when it is negative. If the value occupies less than the number of positions specified by w, the output is padded with spaces; if the value requires more positions than that specified by w, the width specification is ignored. Here’s another example:

```
Console::WriteLine(L"Packages:{0,3} Weight: {1,5:F2} pounds.",
packageCount, packageWeight);
```

The package count is output with a field width of 3 and the weight with a field width of 5, so the output will be:

> Packages: 25 Weight: 7.50 pounds.

There are other format specifiers that enable you to present various types of data in different ways. Here are some of the most useful format specifications:

| FORMAT SPECIFIER | DESCRIPTION |
|---|---|
| C or c | Outputs the value as a currency amount. |
| D or d | Outputs an integer as a decimal value. If you specify the precision to be more than the number of digits, the number will be padded with zeroes to the left. |
| E or e | Outputs a floating-point value in scientific notation, that is, with an exponent. The precision value will indicate the number of digits to be output following the decimal point. |
| F or f | Outputs a floating-point value as a fixed-point number of the form +dddd.dd . . . |
| G or g | Outputs the value in the most compact form, depending on the type of the value and whether you have specified the precision. If you don’t specify the precision, a default precision value will be used. |
| N or n | Outputs the value as a fixed-point decimal value using comma separators between each group of three digits when necessary. |
| X or x | Outputs an integer as a hexadecimal value. Upper or lowercase hexadecimal digits will be output depending on whether you specify X or x. |