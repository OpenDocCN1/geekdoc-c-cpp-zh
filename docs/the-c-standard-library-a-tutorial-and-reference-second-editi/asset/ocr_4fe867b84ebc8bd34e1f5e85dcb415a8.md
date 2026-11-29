be parsed reliably, but user input cannot. With the argument fs, other facets used during parsing are determined. Whether other flags from fs have any influence on the parsing is not specified.

| Expression | Meaning |
|---|---|
| `tg.get(beg,end,fs,err,f,tmChar)` | Parses the character sequence `[beg,end)` according to the conversion specifier `fmtChar` (since C++11) |
| `tg.get(beg,end,fs,err,f,tmChar,mod)` | Parses the character sequence `[beg,end)` according to the conversion specifier `fmtChar` and the modifier `mod` (since C++11) |
| `tg.get(beg,end,fs,err,f,tmBeg,tmEnd)` | Parses the character sequence `[beg,end)` according to the character sequence `[fmtBeg,fmtEnd)` (since C++11) |
| `tg.get_time(beg,end,fs,err,t)` | Parses the character sequence `[beg,end)` as the time produced by the X specifier for `strftime()` |
| `tg.get_date(beg,end,fs,err,t)` | Parses the character sequence `[beg,end)` as the date produced by the x specifier for `strftime()` |
| `tg.get_weekday(beg,end,fs,err,t)` | Parses the character sequence `[beg,end)` as the name of the weekday |
| `tg.get_monthname(beg,end,fs,err,t)` | Parses the character sequence `[beg,end)` as the name of the month |
| `tg.get_year(beg,end,fs,err,t)` | Parses the character sequence `[beg,end)` as the year |
| `tg.date_order()` | Returns the date order used by the facet |

# Table 16.19. Members of the time_get<> Facet

All functions return an iterator that has the position immediately after the last character read. The parsing stops if parsing is complete or if an error occurs (for example, because a string could not be parsed as a date).

Available since C++11, get() reads the values according to the passed format, which is either a conversion character without the leading % plus optional modifier or a format string, passed as beginning and end of a character sequence.

Note the following:

+   • A function reading the name of a weekday or a month reads both abbreviated names and full names. If the abbreviation is followed by a letter, which would be legal for a full name, the function attempts to read the full name. If this fails, the parsing fails, even though an abbreviated name was already parsed successfully.

+   • Whether a function that is parsing a year allows two-digit years is unspecified. The year that is assumed for a two-digit year, if it is allowed, is also unspecified.