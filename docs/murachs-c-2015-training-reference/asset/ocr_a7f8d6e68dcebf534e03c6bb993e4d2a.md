# Some of the constants in the FormBorderStyle enumeration

| Constant | Description |
|---|---|
| FormBorderStyle.FixedDialog | A fixed, thick border typically used for dialog boxes. |
| FormBorderStyle.FixedSingle | A single-line border that isn't resizable. |
| FormBorderStyle.Sizable | A resizable border |

# A statement that uses the FormBorderStyle enumeration

```
this.FormBorderStyle = FormBorderStyle.FixedSingle;
```

# The syntax for declaring an enumeration

```
enum EnumerationName [: type]
{
    ConstantName1 [= value][,
    ConstantName2 [= value]]...
}
```

# An enumeration that sets the constant values to 0, 1, and 2

```
enum Terms
{
    Net30Days,
    Net60Days,
    Net90Days
}
```

# An enumeration that sets the constant values to 30, 60, and 90

```
enum TermValues : short
{
    Net30Days = 30,
    Net60Days = 60,
    Net90Days = 90
}
```

# Statements that use the constants in these enumerations

```
Terms t = Terms.Net30Days;
int i = (int) Terms.Net30Days;    // i is 0
int i = (int) TermValues.Net60Days; // i is 60
string s = Terms.Net30Days.ToString(); // s is "Net30Days"
```

# Description

+   - An enumeration defines a set of related constants. Each constant is known as a member of the enumeration.
+   - By default, an enumeration uses the int type and sets the first constant to 0, the second to 1, and so on.
+   - To use one of the other integer data types, you can code a colon after the enumeration name followed by the data type.
+   - To specify other values for the constants, you can code an equal sign after the constant name followed by the integer value.