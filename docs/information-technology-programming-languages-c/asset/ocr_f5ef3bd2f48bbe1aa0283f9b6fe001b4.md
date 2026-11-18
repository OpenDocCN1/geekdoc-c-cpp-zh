```
ios_base::iostate& err, tm* t, const char_type* fmt,
const char_type* ftend) const;

static locale::id id;

protected:
-time_get();
virtual dateorder do_date_order() const;
virtual iter_type do_get_time(iter_type s, iter_type end, ios_base&,
ios_base::iostate& err, tm* t) const;
virtual iter_type do_get_date(iter_type s, iter_type end, ios_base&,
ios_base::iostate& err, tm* t) const;
virtual iter_type do_get_weekday(iter_type s, iter_type end, ios_base&,
ios_base::iostate& err, tm* t) const;
virtual iter_type do_get_monthname(iter_type s, iter_type end, ios_base&,
ios_base::iostate& err, tm* t) const;
virtual iter_type do_get_year(iter_type s, iter_type end, ios_base&,
ios_base::iostate& err, tm* t) const;
virtual iter_type do_get(iter_type s, iter_type end, ios_base&,
ios_base::iostate& err, tm* t, char format, char modifier) const;
};
```

1 time_get is used to parse a character sequence, extracting components of a time or date into a struct
tm object. Each get member parses a format as produced by a corresponding format specifier to time_
put<>::put. If the sequence being parsed matches the correct format, the corresponding members of the
struct tm argument are set to the values used to produce the sequence; otherwise either an error is reported
or unspecified values are assigned.243)

2 If the end iterator is reached during parsing by any of the get() member functions, the member sets
ios_base::eofbit in err.

# 25.4.5.1.1 time_get members

+   1 Returns: do_date_order().
+   iterator_type get_time(iter_type s, iter_type end, ios_base& str,
+   ios_base::iostate& err, tm* t) const;
+   
+   2 Returns: do_get_time(s, end, str, err, t).
+   iterator_type get_date(iter_type s, iter_type end, ios_base& str,
+   ios_base::iostate& err, tm* t) const;
+   
+   3 Returns: do_get_date(s, end, str, err, t).
+   iterator_type get_weekday(iter_type s, iter_type end, ios_base& str,
+   ios_base::iostate& err, tm* t) const;
+   iterator_type get_monthname(iter_type s, iter_type end, ios_base& str,
+   ios_base::iostate& err, tm* t) const;
+   
+   4 Returns: do_get_weekday(s, end, str, err, t) or do_get_monthname(s, end, str, err, t).
+   iterator_type get_year(iter_type s, iter_type end, ios_base& str,
+   ios_base::iostate& err, tm* t) const;

243) In other words, user confirmation is required for reliable parsing of user-entered dates and times, but machine-generated
formats can be parsed reliably. This allows parsers to be aggressive about interpreting user variations on standard formats.