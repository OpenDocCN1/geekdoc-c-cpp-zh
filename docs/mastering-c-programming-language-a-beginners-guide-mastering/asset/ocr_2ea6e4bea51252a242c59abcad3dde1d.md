| "==" | The padding is forced to come after the sign but before the numbers. This is used to print fields with the +000000120 format. Only numeric types can use this alignment option. |
| --- | --- |
| "^^") | The field is forced to be centered in the given area. |

Unless a minimum field width is specified, the field width will always be the same as the data used to fill it; therefore, the alignment option is irrelevant in this case. Only number types have the sign option, which might be one of the following:

| Option | Meaning |
| --- | --- |
| "+ " | This indicates that a sign should be used for both positive as well as negative numbers. |
| "- " | This indicates that a sign should be used only for negative numbers (this is the default behavior). |
| space | This indicates that a leading space should be used on positive numbers and a minus sign on negative numbers. |

The "#" option forces the converter to use the other form. For each kind, the alternative form is specified differently. This option supports only integer and floating-point types. This option adds the prefix "0b" ("0B"), "0", or "0x" ("0X") to the output value for integers and to binary, octal, or hexadecimal output. The case of the type specifier determines whether the prefix is lower-case or upper-case; the prefix "0x" is used for the type "x", whereas "0X" is used for