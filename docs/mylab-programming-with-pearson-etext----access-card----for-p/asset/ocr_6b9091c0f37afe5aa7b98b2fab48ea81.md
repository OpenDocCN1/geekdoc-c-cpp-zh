# DISPLAY 6.5 Formatting Flags for setf

| Flag | Meaning | Default |
| :--- | :--- | :--- |
| ios::fixed | If this flag is set, floating-point numbers are not written in e-notation. (Setting this flag automatically unsets the flag ios::scientific.) | Not set |
| ios::scientific | If this flag is set, floating-point numbers are written in e-notation. (Setting this flag automatically unsets the flag ios::fixed.) If neither ios::fixed nor ios::scientific is set, then the system decides how to output each number. | Not set |
| ios::showpoint | If this flag is set, a decimal point and trailing zeros are always shown for floating-point numbers. If it is not set, a number with all zeros after the decimal point might be output without the decimal point and following zeros. | Not set |
| ios::showpos | If this flag is set, a plus sign is output before positive integer values. | Not set |
| ios::right | If this flag is set and some field-width value is given with a call to the member function width, then the next item output will be at the right end of the space specified by width. In other words, any extra blanks are placed *before* the item output. (Setting this flag automatically unsets the flag ios::left.) | Set |
| ios::left | If this flag is set and some field-width value is given with a call to the member function width, then the next item output will be at the left end of the space specified by width. In other words, any extra blanks are placed *after* the item output. (Setting this flag automatically unsets the flag ios::right.) | Not set |

The flag `ios::showpoint` tells the stream to always include a decimal point in floating-point numbers, such as numbers of type `double`. So if the number to be output has a value of 2.0, then it will be output as 2.0 and not simply as 2; that is, the output will include the decimal point even if all the digits after the decimal point are 0. Some common flags and the actions they cause are described in Display 6.5.

Another useful flag is `ios::showpos`. If this flag is set for a stream, then positive numbers output to that stream will be written with the plus sign in front of them. If you want a plus sign to appear before positive numbers, insert the following:

```
cout.setf(ios::showpos);
```

Minus signs appear before negative numbers without setting any flags.