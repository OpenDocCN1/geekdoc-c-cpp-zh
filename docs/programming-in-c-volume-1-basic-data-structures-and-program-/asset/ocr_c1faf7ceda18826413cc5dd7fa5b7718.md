# 4.2.3.2 Output format specifiers

In the format control sequence, there are symbols that indicate types of output data. They are called “type specifiers.” Figure 4.13 shows the most frequently used type specifiers, such as %d, %f, %c, %s, and so on. It suffices to know these in an early stage of learning.

| Type specifier | Meaning | Notes |
|---|---|---|
| %d | Output integer in signed decimal form | • The letter can be uppercase in type specifier |
| %o | Output integer in unsigned octal form | |
| %x | Output integer in unsigned hexadecimal form | |
| %u | Output integer in unsigned decimal form | • Sub-specifiers can be inserted between % and type specifier |
| %f | Output real number with fractional part | |
| %e | Output real number in exponential form | |
| %g | Output real number in the form with smallest width | • “0” marks the end of a string. It is inserted automatically by the system. |
| %c | Output a single character | |
| %s | Output a string | |
| %% | Output character % (starting from the specified address and ending at “\0”) | |

Figure 4.13: Output format specifiers.

# 4.2.3.3 Structure of format control sequence

The format control sequence is a sequence of normal characters and format specifiers wrapped by double quotation marks. It is used to specify types, formats, and number of output data. The structure of the format control sequence of printf function is shown in Figure 4.14. Note that parts inside [ ] are optional.

| % | | m | . | n | h/l | Type specifier |
|---|---|---|---|---|---|---|
| Beginning specifier | [Flag specifier] | [Width specifier] | | [Precision specifier] | [Length specifier] | Type specifier character |

Figure 4.14: Format control sequence of printf function.

# 4.2.3.4 Subspecifiers

As shown in Figure 4.15, we can insert subspecifiers between % and type specifiers to adjust the number of significant figures (e.g., number of digits in the fractional part) or justification of output data.

+   - Example of subspecifiers:
+   - %1d: Output as long decimal integers.
+   - %1.f: Output as double type.
+   - %m.nf: Right-justify output, m indicates the width of the output field, n indicates the number of digits in the fractional part or the number of characters.
+   - %-m.nf: Left-justify output, m indicates the width of the output field, n indicates the number of digits in the fractional part or the number of characters.