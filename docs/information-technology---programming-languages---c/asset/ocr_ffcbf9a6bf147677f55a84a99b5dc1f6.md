Effects: Destroys an object of class Init. If there are no other instances of the class still in existence, calls cout.flush(), cerr.flush(), clog.flush(), wcout.flush(), wcerr.flush(), wclog.flush().

# 27.5.3.2 ios_base state functions [fmtflags.state]

+   fmtflags flags() const;
+   1 Returns: The format control information for both input and output.
+   fmtflags(fmtflags fmtfl);
+   2 Postcondition: fmtfl == flags().
+   3 Returns: The previous value of flags()).
+   fmtflags setf(fmtflags fmtfl);
+   4 Effects: Sets fmtfl in flags().
+   5 Returns: The previous value of flags().
+   fmtflags setf(fmtflags fmtfl, fmtflags mask);
+   6 Effects: Clears mask in flags(), sets fmtfl & mask in flags()).
+   7 Returns: The previous value of flags()).
+   void unsetf(fmtflags mask);
+   8 Effects: Clears mask in flags()).
+   streamsize precision() const;
+   9 Returns: The precision to generate on certain output conversions.
+   streamsize precision(streamsize prec);
+   10 Postcondition: prec == precision().
+   11 Returns: The previous value of precision().
+   streamsize width() const;
+   12 Returns: The minimum field width (number of characters) to generate on certain output conversions.
+   streamsize width(streamsize wide);
+   13 Postcondition: wide == width().
+   14 Returns: The previous value of width().

# 27.5.3.3 ios_base functions [ios.base.locales]

+   locale imbue(const locale& loc);
+   1 Effects: Calls each registered callback pair (fn,index) (27.5.3.6) as (*fn)(imbue_event,*this,index) at such a time that a call to ios_base::getloc() from within fn returns the new locale value loc.
+   2 Returns: The previous value of getloc().
+   3 Postcondition: loc == getloc().

§ 27.5.3.3