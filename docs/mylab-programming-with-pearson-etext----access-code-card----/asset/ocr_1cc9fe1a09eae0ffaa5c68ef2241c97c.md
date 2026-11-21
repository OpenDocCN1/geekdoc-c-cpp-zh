state. All these manipulators belong to class ios_base. We show examples of most of these stream manipulators in the next several sections.

| Manipulator | Description |
| :--- | :--- |
| skipws | Skip white-space characters on an input stream. This setting is reset with stream manipulator noskipws. |
| left | Left justify output in a field. Padding characters appear to the right if necessary. |
| right | Right justify output in a field. Padding characters appear to the left if necessary. |
| internal | Indicate that a number's sign should be left justified in a field and a number's magnitude should be right justified in that same field (i.e., padding characters appear between the sign and the number). |
| boolalpha | Specify that bool values should be displayed as the word true or false. The manipulator noboolalpha sets the stream back to displaying bool values as 1 (true) and 0 (false). |
| dec | Specify that integers should be treated as decimal (base 10) values. |
| oct | Specify that integers should be treated as octal (base 8) values. |
| hex | Specify that integers should be treated as hexadecimal (base 16) values. |
| showbase | Specify that the base of a number is to be output ahead of the number (a leading 0 for octals; a leading 0x or 0X for hexadecimals). This setting is reset with stream manipulator noshowbase. |
| showpoint | Specify that floating-point numbers should be output with a decimal point. This is used normally with fixed to guarantee a certain number of digits to the right of the decimal point, even if they're zeros. This setting is reset with stream manipulator noshowpoint. |
| uppercase | Specify that uppercase letters (i.e., X and A through F) should be used in a hexadecimal integer and that uppercase E should be used when representing a floating-point value in scientific notation. This setting is reset with stream manipulator nouppercase. |
| showpos | Specify that positive numbers should be preceded by a plus sign (+). This setting is reset with stream manipulator noshowpos. |
| scientific | Specify output of a floating-point value in scientific notation. |
| fixed | Specify output of a floating-point value in fixed-point notation with a specific number of digits to the right of the decimal point. |

Fig. 13.12 | format state stream manipulators from <iostream>.

# 13.7.1 Trailing Zeros and Decimal Points (showpoint)

Stream manipulator showpoint is a sticky setting that forces a floating-point number to be output with its decimal point and trailing zeros. For example, the floating-point value 79.0 prints as 79 without using showpoint and prints as 79.000000 (or as many trailing zeros as are specified by the current precision) using showpoint. To reset the showpoint setting, output the stream manipulator noshowpoint. The program in Fig. 13.13 shows how to use stream manipulator showpoint to control the printing of trailing zeros and decimal points for floating-point values. Recall that the default precision of a floating-point