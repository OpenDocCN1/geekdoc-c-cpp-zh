| Identifier | Meaning |
| --- | --- |
| clock_t | Type of numeric values of elapsed CPU time returned by clock() |
| time_t | Type of numeric values representing timepoints |
| struct tm | Type of "broken down" calendar time |
| clock() | Yields the elapsed CPU time in CLOCKS_PER_SEC seconds |
| time() | Yields the current time as numeric value |
| difftime() | Yields the difference of two time_t in seconds as double |
| localtime() | Converts a time_t into a struct tm taking time zone into account |
| gmtime() | Converts a time_t into a struct tm not taking time zone into account |
| asctime() | Converts a struct tm into a standard calendar time string |
| strftime() | Converts a struct tm into a user-defined calendar time string |
| ctime() | Converts a time_t into a standard calendar time string taking time zone into account (shortcut for asctime(localtime(t))) |
| mktime() | Converts a struct tm into a time_t and queries weekday and day of the year |

Table 5.25. Definitions in <ctime>

Note that time_t usually is just the number of seconds since the UNIX epoch, which is January 1, 1970. However, according to the C and C++ standard, this is not guaranteed.

# Conversions between Timepoints and Calendar Time

The convenience function to transfer a timepoint to a calendar time string was already discussed in Section 5.7.3, page 153. Here is a header file that also allows converting calendar times into timepoints:

```
// util/timepoint.hpp
#include <chrono>
#include <ctime>
#include <string>

// convert timepoint of system clock to calendar time string
inline
std::string asString (const std::chrono::system_clock::time_point& tp)
{
  // convert to system time:
  std::time_t t = std::chrono::system_clock::to_time_t(tp);
  std::string ts = ctime(&t);        // convert to calendar time
  ts.resize(ts.size()-1);            // skip trailing newline
}
  return ts;
}
```