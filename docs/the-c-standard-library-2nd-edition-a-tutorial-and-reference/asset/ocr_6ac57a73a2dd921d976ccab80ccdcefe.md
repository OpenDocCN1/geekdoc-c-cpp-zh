| Specifier | Meaning | Example |
| :--- | :--- | :--- |
| %a | Abbreviated weekday | Mon |
| %A | Full weekday | Monday |
| %b | Abbreviated month name | Jul |
| %B | Full month name | July |
| %c | Locale's preferred date and time representation | Jul 12 21:53:22 1998 |
| %d | Day of the month | 12 |
| %H | Hour of the day using a 24-hour clock | 21 |
| %I | Hour of the day using a 12-hour clock | 9 |
| %j | Day of the year | 193 |
| %m | Month as decimal number | 7 |
| %M | Minutes | 53 |
| %p | Morning or evening (AM or PM) | PM |
| %S | Seconds | 22 |
| %U | Week number starting with the first Sunday | 28 |
| %W | Week number starting with the first Monday | 28 |
| %w | Weekday as a number (Sunday == 0) | 0 |
| %x | Locale's preferred date representation | Jul 12 1998 |
| %X | Locale's preferred time representation | 21:53:22 |
| %y | The year without the century | 98 |
| %Y | The year with the century | 1998 |
| %Z | The time zone | MEST |
| %% | The literal % | % |

# Table 16.17. Conversion Specifiers for strftime()

| Expression | Meaning |
| :--- | :--- |
| tp.put(to, fs, fill, val, cvt) | Converts, using the conversion specifier cvt |
| tp.put(to, fs, fill, val, cvt, mod) | Converts, using the conversion specifier cvt and modifier mod |
| tp.put(to, fs, fill, val, cbeg, cend) | Converts according to the format string [cbeg, cend) |

# Table 16.18. Members of the time_put<> Facet

The third form of put() uses the beginning and end of a character sequence [cbeg, cend) specifying the required format by using the conversion specifiers to strftime(). This character sequence guides the conversion very much like strftime(). It scans the string and writes every character that is not part of a conversion specification to the output iterator to. If it encounters a conversion specification introduced by the character %, it extracts an optional modifier and the conversion specifier and acts like the second form of put() for them. After that, put() continues to scan the string. Note that this form of put() is somewhat unusual because it does not call a corresponding virtual do_put() member function as introduced in Section 16.4, page 869. Instead, it calls the correspond-