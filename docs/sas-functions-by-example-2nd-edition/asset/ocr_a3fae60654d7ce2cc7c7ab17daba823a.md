# **Function: ZIPFIPS**

**Purpose:** To convert a ZIP code (character or numeric) to a two-digit FIPS code (numeric).

# **Syntax:** `ZIPFIPS (zip-code)`

`zip-code` is a numeric variable, expression, or constant (for a ZIP code starting with 0, the leading 0 is not necessary) or a character variable, expression, or constant.

# **Examples**

For these examples, ZIPN = 12345, ZIPC = '08822'.

| Function | Returns |
| :--- | :--- |
| ZIPFIPS (ZIPN) | 36 |
| ZIPFIPS (ZIPC) | 34 |
| ZIPFIPS (2*12222) | 51 |

See Program 11.3 for a sample program.

# **Function: ZIPNAME**

**Purpose:** To convert a ZIP code (character or numeric) to a state name (in uppercase).

# **Syntax:** `ZIPNAME (zip-code)`

`zip-code` is a numeric variable, expression, or constant (for a ZIP code starting with 0, the leading 0 is not necessary) or a character variable, expression, or constant.