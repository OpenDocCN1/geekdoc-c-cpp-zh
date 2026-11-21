# # How to format numbers, dates, and times

In chapter 4, you learned how to apply standard numeric formats to numbers. Then, earlier in this chapter, you learned how to apply standard formats to dates and times. However, you can also apply custom formatting to numbers, dates, and times.

# ## How to format numbers

Figure 9-10 shows how to use the Format method of the String class to format numbers. Because this is a static method, you access it directly from the String class rather than from an instance of this class. The result of this method is a string that contains the formatted number.

As you can see in the syntax for this method, the first argument is a string. This string contains the format specifications for the value or values to be formatted. Following this string, you specify one or more values that you want to format. In most cases, you’ll use this method to format a single value.

For each value to be formatted, you code a format specification within the string argument. This specification is divided into three parts. The first part indicates the value to be formatted. Because the values are numbered from zero, you’ll usually code a zero to indicate that the first value is to be formatted. The next part indicates the width of the formatted value along with its alignment. In most cases, you’ll omit this part of the specification.

The third part of the format specification contains the actual format string. This string can contain multiple formats. If only one format is specified, it’s used for all numbers. If two formats are specified, the first is used for positive numbers and zero values, and the second is used for negative numbers. If all three formats are specified, the first is used for positive values, the second is used for negative numbers, and the third is used for zero values.

Each format can consist of one of the standard numeric formatting codes listed in this figure. If, for example, you want to format a number as currency, you can code a statement like the first statement in this figure. Here, the format specification, which is enclosed in braces, indicates that the first value (0) should be formatted with the currency format (c). Then, this specification is enclosed in quotes to indicate that it is a string literal. That way, it can be passed as an argument to the Format method of the String class.

If the standard numeric formatting codes don’t provide the format you want, you can create your own using the custom codes presented in this figure. For instance, the second statement uses these codes to create a custom currency format. Here, the first format indicates that positive numbers and the value 0 should be formatted with a decimal and thousands separators (if appropriate). In addition, the first digit to the left of the decimal point and the first two digits to the right of the decimal are always included, even if they’re zero. The other digits are included only if they’re non-zero.