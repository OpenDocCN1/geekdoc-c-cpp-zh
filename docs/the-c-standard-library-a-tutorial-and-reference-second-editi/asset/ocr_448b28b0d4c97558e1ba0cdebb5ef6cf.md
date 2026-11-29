For example, the statement

```
std::cout << std::scientific << std::showpoint
          << std::setprecision(8)
          << 0.123456789 << std::endl;
```
produces this output:
1.23456789e-01

Note that `setprecision()` is a manipulator with an argument, so you must include the header file `<iomanip>` to use it.

# 15.7.7 General Formatting Definitions

Two more format flags complete the list of formatting flags: skipws and unitbuf (Table 15.29).

| Flag | Meaning |
| :--- | :--- |
| skipws | Skips leading whitespaces automatically when reading a value with operator >> |
| unitbuf | Flushes the output buffer after each write operation |

Table 15.29. Other Formatting Flags

By default, ios::skipws is set, which means that leading whitespaces are skipped by operator >>. Often, it is useful to have this flag set. For example, with it set, reading the separating spaces between numbers explicitly is not necessary. However, this implies that reading space characters using operator >> is not possible because leading whitespaces are always skipped.

With ios::unitbuf, the buffering of the output is controlled. When it is set, output is unbuffered, which means that the output buffer is flushed after each write operation. By default, this flag is not set for most streams. However, for the streams cerr and wcerr, this flag is set initially.

Both flags can be manipulated using the manipulators presented in Table 15.30.

| Manipulator | Meaning |
| :--- | :--- |
| skipws | Skips leading whitespaces with operator >> (sets the flag ios::skipws) |
| noskipws | Does not skip leading whitespaces with operator >> (clears the flag ios::skipws) |
| unitbuf | Flushes the output buffer after each write operation (sets the flag ios::unitbuf) |
| nounitbuf | Does not flush the output buffer after each write operation (clears the flag ios::unitbuf) |

Table 15.30. Manipulators for Other Formatting Flags