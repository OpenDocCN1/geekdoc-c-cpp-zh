To put the names together, you use the concatenate operator (||). The TRIM function is used to trim trailing blanks from each of the words (which are all 15 bytes in length), before putting them together. Without the TRIM function, there are extra spaces between each of the names (see the variable WITHOUT). The following listing demonstrates that the program works as desired.

| Name | Without |
|---|---|
| Ronald Cody | Ronald   Cody |
| Julia Child | Julia    Child |
| Henry Ford | Henry    Ford |
| Lee Harvey Oswald | Lee   Harvey   Oswald |

# Function: TRIMN

Purpose: To remove trailing blanks from a character value. This is especially useful when you want to concatenate several strings together and each string may contain trailing blanks. The difference between TRIM and TRIMN is that the TRIM function returns a single blank for a blank string, while TRIMN returns a null string (zero blanks).

# Syntax: TRIMN(character-value)

character-value is any SAS character value.

Important note: The length of the variable returned by the TRIMN function will be the same length as the argument, unless the length of this variable has been previously defined. If the result of the TRIMN function is assigned to a variable with a length longer than the trimmed argument, the resulting variable will be padded with blanks.

# Examples

For these examples, STRING1 = "ABC " and STRING2 = " XYZ".