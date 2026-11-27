| Manipulator | Description |
| :--- | :--- |
| decimal | Displays subsequent numbers in decimal format. |
| oct | Writes new line and flushes output stream. |
| endl | Uses fixed notation for floating-point numbers. |
| fixed | Formats output stream. |
| float | Inputs or outputs in hexadecimal. |
| hex | Left justifies output. |
| left | Inputs or outputs in octal. |
| oct | Right justifies output. |
| right | Uses scientific notation. |
| scientific | Uses scientific notation for floating-point numbers. |
| setfill(char) | Sets fill character. |
| setprecision(n) | Sets floating-point precision to n. |
| setw(n) | Sets width of output field to n. |
| showpoint | Forces decimal point and trailing zeros to be displayed. |
| noshowpoint | Prints no trailing zeros and drops decimal point if possible. |
| showpos | Prints + with nonnegative numbers. |
| noshowpos | Prints + with nonnegative numbers. |
| skipws | |
| noskipws | |

You have already encountered some of these manipulators in Chapter 3. The oct, dec, and hex manipulators can be used with both input and output streams to change the number base to be read or written using the octal, decimal, or hexadecimal number systems. For example, octal 15 will print the number 83 in octal, decimal, and hexadecimal, then decimal again.

Program 13-6