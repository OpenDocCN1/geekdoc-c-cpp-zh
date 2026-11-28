for character classification all take a bitmask as an argument, which is formed by combinations of the values defined in ctype_base. To create bitmasks as needed, you can use the operators for bit manipulation (|, &, ^, and ~). A character matches this mask if it is any of the characters identified by the mask.

| Value | Meaning |
| :--- | :--- |
| ctype_base::alnum | Tests for letters and digits (equivalent to alpha|digit) |
| ctype_base::alpha | Tests for letters |
| ctype_base::blank | Tests for space or tabulator (since C++11) |
| ctype_base::cntrl | Tests for control characters |
| ctype_base::digit | Tests for decimal digits |
| ctype_base::graph | Tests for punctuation characters, letters, and digits (equivalent to alnum|punct) |
| ctype_base::lower | Tests for lowercase letters |
| ctype_base::print | Tests for printable characters |
| ctype_base::punct | Tests for punctuation characters |
| ctype_base::space | Tests for space characters |
| ctype_base::upper | Tests for uppercase letters |
| ctype_base::xdigit | Tests for hexadecimal digits |

Table 16.23. Character Mask Values Used by ctype<>

# Specialization of ctype<> for Type char

For better performance of the character classification functions, the facet ctype is specialized for the character type char. This specialization does not delegate the functions dealing with character classification (is(), scan_is(), and scan_not()) to corresponding virtual functions. Instead, these functions are implemented inline using a table lookup. For this case, additional members are provided (Table 16.24).

| Expression | Effect |
| :--- | :--- |
| ctype<char>::table_size | Returns the size of the table (>=256) |
| ctype<char>::classic_table() | Returns the table for the "classic" C locale |
| ctype<char>::table(table, del=false) | Creates the facet with table table |
| ct.table() | Returns the current table of facet ct |

Table 16.24. Additional Members of ctype<char>

6 Before C++11, ctype<char>::table() and ctype<char>::classic_table() were accidentally specified to be protected instead of public members.