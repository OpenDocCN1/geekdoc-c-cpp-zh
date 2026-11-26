```
Syntax, VALIDVARNAME=
VALIDVARNAME=V7|UPCASE|ANY
```

V7 specifies that variable names must follow these rules:

+   - SAS variable names can be up to 32 characters long.
+   - The first character must begin with a letter of the Latin alphabet (A - Z, either uppercase or lowercase) or an underscore (_). Subsequent characters can be letters of the Latin alphabet, numerals, or underscores.
+   - Trailing blanks are ignored. The variable name alignment is left-justified.
+   - A variable name cannot contain blanks or special characters except for an underscore.
+   - A variable name can contain mixed-case letters. SAS stores and writes the variable name in the same case that is used in the first reference to the variable. However, when SAS processes a variable name, SAS internally converts it to uppercase. Therefore, you cannot use the same variable name with a different combination of uppercase and lowercase letters to represent different variables. For example, cat, Cat, and CAT all represent the same variable.
+   - Do not assign variables the names of special SAS automatic variables (such as _N_ and _ERROR_) or variable list names (such as _NUMERIC_, _CHARACTER_, and _ALL_) to variables.

UPCASE specifies that the variable name follows the same rules as V7, except that the variable name is uppercase, as in earlier versions of SAS.

ANY specifies that SAS variable names must follow these rules:

+   - The name can begin with or contain any characters, including blanks, national characters, special characters, and multi-byte characters.
+   - The name can be up to 32 bytes long.
+   - The name cannot contain any null bytes.
+   - Leading blanks are preserved, but trailing blanks are ignored.
+   - The name must contain at least one character. A name with all blanks is not permitted.
+   - A variable name can contain mixed-case letters. SAS stores and writes the variable name in the same case that is used in the first reference to the variable. However, when SAS processes a variable name, SAS internally converts it to uppercase. Therefore, you cannot use the same variable name with a different combination of uppercase and lowercase letters to represent different variables. For example, cat, Cat, and CAT all represent the same variable.

> Note: If you use characters other than the ones that are valid when VALIDVARNAME=V7, then you must express the variable name as a name literal and set VALIDVARNAME=ANY. If the name includes either a percent sign (%) or an ampersand (&), then use single quotation marks in the name literal to avoid interaction with the SAS macro facility.

> CAUTION: Throughout SAS, using the name literal syntax with SAS member names that exceed the 32-byte limit or have excessive embedded quotation marks might cause unexpected results. The VALIDVARNAME=ANY system option enables compatibility with other DBMS variable (column) naming conventions, such as allowing embedded blanks and national characters.