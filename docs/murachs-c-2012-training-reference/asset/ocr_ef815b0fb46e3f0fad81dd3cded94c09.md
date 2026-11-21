The format for negative numbers is similar. However, this format includes parentheses, which means that negative numbers will be displayed with parentheses around them as shown in the result for this statement. Notice that the parentheses aren't actually formatting codes. They're simply literal values that are included in the output string. The same is true of the dollar signs.

The third statement is similar to the second one, but it includes an additional format for zero values. In this case, a zero value is displayed as the literal “Zero” as you can see in the result for this statement.

The last two statements show how to use standard formatting codes for integers and decimals. In the first statement, an integer is formatted with three digits since the number 3 is included after the formatting code. In the second statement, a decimal is formatted with two decimal places. As you can see, if the number includes more decimal places than are specified, the number is rounded.

The example at the bottom of this figure shows how you can use the Format method to format two numbers. Here, the string argument includes text in addition to the format specification for each of the two values to be formatted. In this case, the first value is formatted according to the first format specification, and the second value according to the second format specification.

# How to format dates and times

You can also use the Format method of the String class to format dates and times. This method works the same way that it does for numeric formatting, but you use the standard and custom formatting codes for DateTime values that are presented in figure 9-11. The examples in this figure show how this works. If you understand how to use this method to format numbers, you shouldn’t have any trouble using it to format dates and times.