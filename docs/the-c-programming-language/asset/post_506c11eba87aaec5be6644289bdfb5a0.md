
Representing a negative number using parentheses is achieved by having negative_sign() return a string containing the two characters (). The first character of a sign string is placed where sign is found in the pattern, and the rest of the sign string is placed after all other parts of the pattern. The most common use of this facility is to represent the financial community's convention of using parentheses for negative amounts, but other uses are possible. For example:

```cpp
-$123.45
*$123.45 silly
```

```cpp
// { sign, symbol, value, none } where negative_sign() returns "-"
// { sign, symbol, value, none } where negative_sign() returns "* silly"
```

Each of the values sign, value, and symbol must appear exactly once in a pattern. The remaining value can be either space or none. Where space appears, at least one and possibly more whitespace characters may appear in the representation. Where none appears, except at the end of a pattern, zero or more whitespace characters may appear in the representation.

Note that these strict rules ban some apparently reasonable patterns:

```cpp
pattern pat = { sign, value, none, none }; // error: no symbol
```

The frac_digits() function indicates where the decimal_point() is placed. Often, monetary amounts are represented in the smallest currency unit (§39.4.3). This unit is typically one-hundredth of the major unit (for example, a ¢ is one-hundredth of a $), so frac_digits() is often 2.

Here is a simple format defined as a facet:

```cpp
class My_money_io : public moneypunct<char,true> {
public:
  explicit My_money_io(size_t r = 0) : moneypunct<char,true>(r) {}

  char_type do_decimal_point() const { return ';'; }
  char_type do_thousands_sep() const { return ','; }
  string do_grouping() const { return "\u0030\u0030"; }

  string_type do_curr_symbol() const { return "USD "; }
  string_type do_positive_sign() const { return ""; }
  string_type do_negative_sign() const { return "()"; }

  int do_frac_digits() const { return 2; } // two digits after decimal point

  pattern do_pos_format() const { return pat; }
  pattern do_neg_format() const { return pat; }
private:
  static const pattern pat;
};

const pattern My_money_io::pat { sign, symbol, value, none };
```

### 39.4.3.2 Money Output

The money_put facet writes monetary amounts according to the format specified by moneypunct. Specifically, money_put provides put() functions that place a suitably formatted character representation into the stream buffer of a stream:

| money_put<C, Out = ostreambuf_iterator<C>> facet (§iso.22.4.6.2) | Put value v into buffer position b |
|---|---|
| Out put(Out b, bool intfl, ios_base& s, C fill, long double v) const; | Out put(Out b, bool intfl, ios_base& s, C fill, const string_type& v) const; |

The intfl argument indicates whether a standard four-character “international” currency symbol or a “local” symbol is used (§39.4.3.1).

Given money_put, we can define an output operator for Money (§39.4.3):

```cpp
ostream& operator<< (ostream& s, Money m)
{
    ostream::sentry guard(s); // see §38.4.1
    if (!guard) return s;

    try {
        const money_put<char>& f = use_facet<money_put<char>>(s.getloc());
        if (m==static_cast<long long>(m)) { // If m can be represented as a long long
            if (f.put(s,true,s.fill(),m).failed())
                s.setstate(ios_base::badbit);
        }
        else {
            ostringstream v;
            v << m; // convert to string representation
            if (f.put(s,true,s.fill(),v.str()).failed())
                s.setstate(ios_base::badbit);
        }
    }
    catch (...) {
        handle_ioexception(s); // see §39.4.2.2
    }
    return s;
}
```

If a long long doesn’t have sufficient precision to represent the monetary value exactly, I convert the value to its string representation and output that using the put() that takes a string.

### 39.4.3.3 Money Input

The money_get facet reads monetary amounts according to the format specified by moneypunct. Specifically, money_get provides get() functions that extract a suitably formatted character representation from the stream buffer of a stream:

| money_get<C, In = istreambuf_iterator<C>> facet (§iso.22.4.6.1) | Read [b:e] into v, using formatting rules from s, reporting errors by setting r |
|---|---|
| In get(In b, In e, bool intfl, ios_base& s, ios_base::iostate& r, long double& v) const; | In get(In b, In e, bool intfl, ios_base& s, ios_base::iostate& r, string_type& v) const; |

A well-defined pair of money_get and money_put facets will provide output in a form that can be read back in without errors or loss of information. For example:

```cpp
int main()
{
    Money m;
    while (cin>>m)
        cout << m << "\n";
}
```

The output of this simple program should be acceptable as its input. Furthermore, the output produced by a second run given the output from a first run should be identical to its input.

A plausible input operator for Money would be:

```cpp
istream& operator>>(istream& s, Money& m)
{
    istream::sentry guard(s);    // see io.sentry
    if (guard) try {
        ios_base::iostate state = 0;    // good
        istreambuf_iterator<char> eos;
        string str;

        use_facet<money_get<char> >(s.getloc()).get(s,eos,true,state,str);

        if (state==0) {    // set value only if get() succeeded
            long long i = stoll(str);      // 36.3.5
            if (errno==ERANGE) {
                state |= ios_base::failbit;
            }
            else {
                m = i;    // set value only if conversion to long long succeeded
            }
            s.setstate(state);
        }
    }
    catch (...) {
        handle_ioexception(s);    // see 39.4.2.2
    }
    return s;
}
```

I use the get() that reads into a string because reading into a double and then converting to a long long could lead to loss of precision.

The largest value that can be exactly represented by a long double may be smaller than the largest value that can be represented by a long long.

## 39.4.4 Date and Time Formatting

Date and time formats are controlled by time_get<C,In> and time_put<C,Out>. The representation of dates and times used is tm (§43.6).

### 39.4.4.1 time_put

A time_put facet takes a point in time presented as a tm and produces a sequence of characters representing it using strftime (§43.6) or an equivalent.

```cpp
time_put<C, Out = ostreambuf_iterator<C>> facet (§10.22.4.5.1)

Out put(Out s, ios_base& f, C fill, const tm* pt, const C* b, const C* e) const;
Out put(Out s, ios_base& f, C fill, const tm* pt, char format, char mod = 0) const;
Out do_put(Out s, ios_base& ib, const tm* pt, char format, char mod) const;
```

A call s=put(s,ib,fill,pt,b,e) copies [b,e) onto the output stream s. For each strftime(§43.6) format character x, with optional modifier mod, it calls do_put(s,ib,pt,x,mod). The possible modifier values are 0 (the default meaning "none"), E, or O. An overriding do_put(s,ib,pt,x,mod) is supposed to format the appropriate parts of *pt into s and return a value pointing to the position in s after the last character written.

A byname version (§39.4, §39.4.1) of messages is provided:

```cpp
template<class C, class Out = ostreambuf_iterator<C>>
class time_put_byname : public time_put<C,Out>
{
    // ...
};
```

### 39.4.4.2 time_get

The basic idea is that a get_time can read what is produced by a put_time using the same strftime(§43.6) format (§43.6):

```cpp
class time_base {
public:
    enum dateorder {
        no_order, // meaning %c %m %d
        dmy,      // meaning "%d/%m/%y"
        mdy,      // meaning "%m/%d/%y"
        ymd,      // meaning "%y/%m/%d"
        ydm       // meaning "%y-%d%m"
    };
};

template<class C, class In = istreambuf_iterator<C>>
class time_get : public locale::facet, public time_base {
public:
    using char_type = C;
    using iter_type = In;
    // ...
}
```

In addition to reading according to a format, there are operations for examining the dateorder and for reading specific parts of date and time representations, such as weekday and monthname:

| **time_get<Char>** facet (§10.22.4.5.1) |
|---|
| Read from `[b:e)` into `pt` |
| **dateorder** `do_date_order()` const; |
| In `get_time(In b, In e, ios_base& ib, ios_base::iostate& err, tm& pt)` const; |
| In `get_date(In b, In e, ios_base& ib, ios_base::iostate& err, tm& pt)` const; |
| In `get_weekday(In b, In e, ios_base& ib, ios_base::iostate& err, tm& pt)` const; |
| In `get_monthname(In b, In e, ios_base& ib, ios_base::iostate& err, tm& pt)` const; |
| In `get_year(In b, In e, ios_base& ib, ios_base::iostate& err, tm& pt)` const; |
| In `get(In b, In e, ios_base& ib, ios_base::iostate& err, tm& pt, char format, char mod)` const; |
| In `get(In b, In e, ios_base& ib, ios_base::iostate& err, tm& pt, char format)` const; |
| In `get(In b, In e, ios_base& ib, ios_base::iostate& err, tm& pt, C* fmtb, C* fmtc)` const; |

A `get()` function reads from `[b:e)` into `pt`, getting its `locale` from `b` and setting `err` in case of error. It returns an iterator pointing to the first unread character in `[b:e)`.

A call `p=get(b,e,ib,pt,format,mod)` reads as indicated by the format character `format` and modifier character `mod`, as specified by `strftime()`. If `mod` is not specified, `mod==0` is used.

A call of `get(b,e,ib,err,pt,fmtb,fmtc)` uses a `strftime()` format presented as a string `[fmtb:fmtc)`. This overload, together with the one with the defaulted modifier, does not have `do_get()` interfaces. Instead, they are implemented by calls to the `do_get()` for the first `get()`. The obvious use of the time and date `facet`s is to provide `locale`-sensitive I/O for a `Date` class. Consider a variant of the `Date` from §16.3:

```cpp
class Date {
  public:
      explicit Date(int d=1, Month m=1, int year={1});
      // ...
      string to_string(const locale& = locale()) const;
};

istream& operator>>(istream& is, Date& d);
ostream& operator<<(ostream& os, Date d);
```

`Date::to_string()` produces a `locale()`-specific `string` using a `stringstream` (§38.2.2):

```cpp
string Date::to_string(const locale& loc) const
{
    ostringstream os;
    os.imbue(loc);
    return os << *this;
}
```

Given `to_string()`, the output operator is trivial:

```cpp
ostream& operator<<(ostream& os, Date d)
{
    return os<<to_string(d,os.getloc());
}
```

The input operator needs to be careful about state:
