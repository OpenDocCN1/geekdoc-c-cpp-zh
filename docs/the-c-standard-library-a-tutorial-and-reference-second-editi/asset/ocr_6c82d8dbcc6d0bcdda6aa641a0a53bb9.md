# 15.7 Formatting

Two concepts influence the definition of I/O formats: Most obviously, there are format flags that define, for example, numeric precision, the fill character, or the numeric base. Apart from this, there exists the possibility of adjusting formats to meet special national conventions. This section introduces the format flags. Section 15.8, page 790, and Chapter 16 describe the aspects of internationalized formatting.

# 15.7.1 Format Flags

The classes ios_base and basic_ios<> have several members that are used for the definition of various I/O formats. For example, some members store the minimum field width or the precision of floating-point numbers or the fill character. A member of type ios::fmtflags stores configuration format defining, for example, whether positive numbers should be preceded by a positive sign or whether Boolean values should be printed numerically or as words.

Some of the format flags form groups. For example, the flags for octal, decimal, and hexadecimal formats of integer numbers form a group. Special masks are defined to make dealing with such groups easier.

| Member Function | Meaning |
| :--- | :--- |
| setf(flags) | Sets flags as additional flags and returns the previous state of all flags |
| setf(flags, grp) | Sets flags as the new flags of the group identified by grp and returns the previous state of all flags |
| unsetf(flags) | Clears flags |
| flags() | Returns all set format flags |
| flags(flags) | Sets flags as the new flags and returns the previous state of all flags |
| copyfmt(stream) | Copies all format definitions from stream |

Several member functions can be used to handle all the format definitions of a stream (see Table 15.10). The functions setf() and unsetf() set or clear, respectively, one or more flags. You can manipulate multiple flags at once by combining them, using the “binary or” operator; that is, operator |. The function flags() can take a mask as the second argument to change all flags in a group before setting the flags of the first argument, which are also limited to a group. This does not happen with the version of setf() that takes only one argument. For example:

```
// set flags showpos and uppercase
std::cout.setf (std::ios::showpos | std::ios::uppercase);

// set only the flag hex in the group basefield
std::cout.setf (std::ios::hex, std::ios::basefield);

// clear the flag uppercase
std::cout.unsetf (std::ios::uppercase);
```