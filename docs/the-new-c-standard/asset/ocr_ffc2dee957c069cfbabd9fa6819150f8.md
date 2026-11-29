# Commentary

This mapping can either occur in translation phase 4 (when the character constant occurs in an expression within a preprocessing directive) or 5 (all other occurrences). Those preprocessing tokens that are part of a preprocessing directive will have the values given them in translation phase 1. The two mapped values need not be the same.

# C++

> An ordinary character literal that contains a single c-char has type char, with value equal to the numerical value of the encoding of the c-char in the execution character set.

> The values of the members of the execution character sets are implementation-defined, ...

> The value of a wide-character literal containing a single c-char has value equal to the numerical value of the encoding of the c-char in the execution wide-character set.

Taken together, these statements have the same meaning as the C specification.

The single-quote ', the double-quote ", the question-mark ?, the backslash \, and arbitrary integer values are representable according to the following table of escape sequences:

+   - single quote ' \'
+   - double quote " \"
+   - question mark ? \?
+   - backslash \\ \\
+   - octal character \octal digits
+   - hexadecimal character \xhexadecimal digits

# Commentary

The standard defines a set of escape sequences that can occur both in character constants and string literals. It does not define a separate set for each kind of constant. A consequence of this single set is that there are multiple representations for some characters, for the two kinds of constants. Being able to prefix both the ' and " characters with a backslash, without needing to know what delimiter they appear between, simplifies the automatic generation of C source code.

The single-quote ' and the double-quote " characters have special meaning within character constants and string literals. The question-mark ? character can have special meaning as part of a trigraph. To denote these characters in source code, some form of escape sequence is required, which in turn adds the escape sequence character (the backslash \ character) to the list of special characters. Preceding any of these special characters with a backslash character is the convention used to indicate that the characters represent themselves, not their special meaning.

Octal and hexadecimal escape sequences provide a mechanism for developers to specify the numeric value of individual execution-time characters within an integer character constant. While the syntax does permit an arbitrary number of digits to occur in a hexadecimal escape sequence, the range of values of an integer character constant cannot be arbitrarily large.

The conversion of these escape sequences occurs in translation phase 5.

# C++

The C++ wording, in Clause 2.13.2p3, does discuss arbitrary integer values and the associated Table 5 includes all of the defined escape sequences.