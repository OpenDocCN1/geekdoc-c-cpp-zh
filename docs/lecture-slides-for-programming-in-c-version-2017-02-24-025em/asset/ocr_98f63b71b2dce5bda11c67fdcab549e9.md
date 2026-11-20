+   - comment starts at hash character (i.e., “#”) and continues until end of line; example:
+       # This comment continues until the end of the line.

+   - supports variables

+   - some important variables used by built-in rules:

| Name | Description |
| --- | --- |
| CXX | C++ compiler command |
| CXXFLAGS | C++ compiler options |
| LDFLAGS | linker options |

+   - to assign value to variable, use equal sign; example:
+       CXX = g++

+   - to substitute value of variable, use dollar sign followed by variable name in parentheses; example:
+       $ (CXX)