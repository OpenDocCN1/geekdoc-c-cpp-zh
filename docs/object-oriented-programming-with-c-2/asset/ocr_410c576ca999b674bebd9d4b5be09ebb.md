# Table 17.1 ios Flags

| Flags | Purpose |
|---|---|
| ios::left | Left-justify output |
| ios::right | Right-justify output |
| ios::internal | Padding after base indicator or sign |
| ios::fixed | Floating point notation (3487.567) |
| ios::scientific | Scientific notation (3.487567E3) |
| ios::dec | Decimal base |
| ios::oct | Octal base |
| ios::hex | Hexadecimal base |
| ios::showbase | Use base indicator on output |
| ios::showpoint | Use decimal point in Floating-point output |
| ios::showpos | Prefix positive numbers with '+' |
| ios::uppercase | Use uppercase letters for hexadecimal output |
| ios::unitbuf | Flush all streams after insertion |
| ios::stdio | Flush stdout and stderr after insertion |
| ios::skipws | Skip white space on input |

The member function unsetf() is the counterpart of the setf(). It is used to unset the flags which were set by the setf() member function.

# EXAMPLE

```
cout.unsetf(ios::left);
```

clears the flag ios::left and forces default justification.

```
cout.unsetf(ios::showpoint);
```

clears the flag ios::showpoint and as a result, suppresses the display of the decimal point in the case of floating point numbers with zeros after the decimal point.

# Program 17.3 To Illustrate Formatting Using ios Functions and Flags

```
#include <iostream.h>
struct emp
{
 int empno;
 char name[20];
 float salary;
};
int main(void)
{
 emp e[3] = {{121, "Nishu", 32300.00},
 {122, "Prashanth", 9450.98},
 {123, "Shyam", 14500.76}};
 cout << " List of Employees \n\n";
 cout << "Empno Name Salary" << "\n\n";
```