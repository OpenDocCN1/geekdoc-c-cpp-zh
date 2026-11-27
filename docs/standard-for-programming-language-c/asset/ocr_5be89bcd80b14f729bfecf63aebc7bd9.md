Effects: Clears mask in flags(), sets fmtfl & mask in flags().
Returns: The previous value of flags().

void unsetf(fmtflags mask);
Effects: Clears mask in flags().

streamsize precision() const;
Returns: The precision to generate on certain output conversions.

streamsize precision(streamsize prec);
Postconditions: prec == precision().
Returns: The previous value of precision().

streamsize width() const;
Returns: The minimum field width (number of characters) to generate on certain output conversions.

streamsize width(streamsize wide);
Postconditions: wide == width().
Returns: The previous value of width().

# 27.5.3.3 ios_base functions [ios.base.locales]

locale imbue(const locale& loc);
Effects: Calls each registered callback pair (fn, index) (27.5.3.6) as (*fn)(imbue_event, *this, index) at such time that a call to ios_base::getloc() from within fn returns the new locale value loc.
Returns: The previous value of getloc().
Postconditions: loc == getloc().

locale getloc() const;
Returns: If no locale has been imbued, a copy of the global C++ locale, locale(), in effect at the time of construction. Otherwise, returns the imbued locale, to be used to perform locale-dependent input and output operations.

# 27.5.3.4 ios_base static members [ios.members.static]

bool sync_with_stdio(bool sync = true);
Returns: true if the previous state of the standard iostream objects (27.4) was synchronized and otherwise returns false. The first time it is called, the function returns true.
Effects: If any input or output operation has occurred using the standard streams prior to the call, the effect is implementation-defined. Otherwise, called with a false argument, it allows the standard streams to operate independently of the standard C streams.
When a standard iostream object str is synchronized with a standard stdio stream f, the effect of inserting a character c by fputc(f, c);
is the same as the effect of
str.rdbuf()->sputc(c);
for any sequences of characters; the effect of extracting a character c by