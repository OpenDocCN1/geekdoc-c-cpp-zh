# 15.7.2 Input/Output Format of Boolean Values

The boolalpha flag defines the format used to read or to write Boolean values. It defines whether a numeric or a textual representation is used for Boolean values (Table 15.12).

| Flag | Meaning |
| --- | --- |
| boolalpha | If set, specifies the use of textual representation;
if not set, specifies the use of numeric representation |

Table 15.12. Flag for Boolean Representation

If the flag is not set (the default), Boolean values are represented using numeric strings. In this case, the value 0 is always used for false, and the value 1 is always used for true. When reading a Boolean value as a numeric string, it is considered to be an error (setting failbit for the stream) if the value differs from 0 or 1.

If the flag is set, Boolean values are written using a textual representation. When a Boolean value is read, the string has to match the textual representation of either true or false. The stream's locale object is used to determine the strings used to represent true and false (see Section 15.8, page 790, and Section 16.2.2, page 865). The standard "C" locale object uses the strings "true" and "false" as representations of the Boolean values.

Special manipulators are defined for the convenient manipulation of this flag (Table 15.13).

| Manipulator | Meaning |
| --- | --- |
| boolalpha | Forces textual representation (sets the flag ios::boolalpha) |
| noboolalpha | Forces numeric representation (clears the flag ios::boolalpha) |

Table 15.13. Manipulators for Boolean Representation

For example, the following statements print b first in numeric and then in textual representation:

```
bool b;
...
std::cout << std::noboolalpha << b << " == "
<< std::boolalpha << b << std::endl;
```

# 15.7.3 Field Width, Fill Character, and Adjustment

Two member functions are used to define the field width and the fill character: width() and fill() (Table 15.14).