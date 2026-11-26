| Manipulator | Description |
| --- | --- |
| Output Manipulators | |
| endl | Inserts a newline character and flushes the stream buffer |
| ends | Inserts a null character |
| Radix Manipulators | |
| dec | Instructs a stream to interpret input or display output in decimal |
| hex | Instructs a stream to interpret input or display output in hexadecimal |
| oct | Instructs a stream to interpret input or display output in octal |
| Representation Manipulators | |
| fixed | Instructs a stream to display in fixed-point notation |
| scientific | Instructs a stream to display in scientific notation |
| Manipulators Supplied by Header <iomanip> | |
| setprecision | Sets decimal point precision as a parameter |
| setw | Sets field width as a parameter |
| setfill | Sets fill character as a parameter |
| setbase | Sets the radix/base, akin to using dec, hex, or oct as a parameter |
| setiosflag | Sets flags via a mask input parameter of type std::ios_base::fmtflags |
| resetiosflag | Restores defaults for a particular type specified by the type contained in std::ios_base::fmtflags |