
```cpp
const string_type& digits) const;
};
```

## 22.4.6.2.1 money_put members

```cpp
iter_type put(iter_type s, bool intl, ios_base& f, char_type fill,
 long double quant) const;
 iter_type put(iter_type s, bool intl, ios_base& f, char_type fill,
 const string_type& quant) const;
```

1 Returns: do_put(s, intl, f, loc, quant)

## 22.4.6.2.2 money_put virtual functions

```cpp
iter_type do_put(iter_type s, bool intl, ios_base& str,
 char_type fill, long double units) const;
 iter_type do_put(iter_type s, bool intl, ios_base& str,
 char_type fill, const string_type& digits) const;
```

1 Effects: Writes characters to s according to the format specified by a moneypunct<charT,Intl> facet reference mp and the character mapping specified by a ctype<charT> facet reference ct obtained from the locale returned by str.getloc(), and str.flags(). The argument units is transformed into a sequence of wide characters as if by
 ct.widen(buf1, buf1 + sprintf(buf1, "%.0Lf", units), buf2)
 for character buffers buf1 and buf2. If the first character in digits or buf2 is equal to ct.widen('-'), then the pattern used for formatting is the result of mp.neg_format(); otherwise the pattern is the result of mp.pos_format(). Digit characters are written, interspersed with any thousands separators and decimal point specified by the format, in the order they appear (after the optional leading minus sign) in digits or buf2. In digits, only the optional leading minus sign and the immediately subsequent digit characters (as classified according to ct) are used; any trailing characters (including digits appearing after a non-digit character) are ignored. Calls str.width(0).

2 Remarks: The currency symbol is generated if and only if (str.flags() & str.showbase) is nonzero. If the number of characters generated for the specified format is less than the value returned by str.width() on entry to the function, then copies of fill are inserted as necessary to pad to the specified width. For the value af equal to (str.flags() & str.adjustfield), if (af == str.internal) is true, the fill characters are placed where none or space appears in the formatting pattern; otherwise if (af == str.left) is true, they are placed after the other characters; otherwise, they are placed before the other characters. [Note: It is possible, with some combinations of format patterns and flag values, to produce output that cannot be parsed using num_get<>::get. — end note]

3 Returns: An iterator pointing immediately after the last character produced.

## 22.4.6.3 Class template money_punct

```cpp
namespace std {
 class money_base {
 public:
 enum part { none, space, symbol, sign, value };
 struct pattern { char field[4]; };
 };
}
```

template <class charT, bool International = false>
class moneypunct : public locale::facet, public money_base {
public:
    typedef charT char_type;
    typedef basic_string<charT> string_type;
    explicit moneypunct(size_t refs = 0);
    charT decimal_point() const;
    charT thousands_sep() const;
    string grouping() const;
    string curr_symbol() const;
    string_type positive_sign() const;
    string_type negative_sign() const;
    int frac_digits() const;
    pattern pos_format() const;
    pattern neg_format() const;
    static locale::id id;
    static const bool intl = International;
protected:
    ~moneypunct();
    virtual charT do_decimal_point() const;
    virtual charT do_thousands_sep() const;
    virtual string do_grouping() const;
    virtual string do_curr_symbol() const;
    virtual string_type do_positive_sign() const;
    virtual string_type do_negative_sign() const;
    virtual int do_frac_digits() const;
    virtual pattern do_pos_format() const;
    virtual pattern do_neg_format() const;
};

1 The moneypunct<> facet defines monetary formatting parameters used by money_get<> and money_put<>. A monetary format is a sequence of four components, specified by a pattern value p, such that the part value static_cast<part>(p.field[i]) determines the ith component of the format.255) In the field member of a pattern object, each value symbol, sign, value, and either space or none appears exactly once. The value none, if present, is not first, the value space, if present, is neither first nor last.

2 Where none or space appears, white space is permitted in the format, except where none appears at the end, in which case no white space is permitted. The value space indicates that at least one space is required at that position. Where symbol appears, the sequence of characters returned by curr_symbol() is permitted, and can be required. Where sign appears, the first (if any) of the sequence of characters returned by positive_sign() or negative_sign() (respectively as the monetary value is non-negative or negative) is required. Any remaining characters of the sign sequence are required after all other format components. Where value appears, the absolute numeric monetary value is required.

3 The format of the numeric monetary value is a decimal number:

```
value ::= units [ decimal-point [ digits ] ] |
       decimal-point digits
```

255) An array of char, rather than an array of part, is specified for pattern::field purely for efficiency.

if frac_digits() returns a positive value, or
value ::= units
otherwise. The symbol decimal-point indicates the character returned by decimal_point(). The other symbols are defined as follows:
units ::= digits [ thousands-sep units ]
digits ::= adigit [ digits ]

In the syntax specification, the symbol adigit is any of the values ct.widen(c) for c in the range '0' through '9', inclusive, and ct is a reference of type const ctype<charT>& obtained as described in the definitions of money_get<> and money_put<>. The symbol thousands-sep is the character returned by thousands_sep(). The space character used is the value ct.widen( ' '). White space characters are those characters c for which ct.is(space, c) returns true. The number of digits required after the decimal point (if any) is exactly the value returned by frac_digits().

4 The placement of thousands-separator characters (if any) is determined by the value returned by grouping(), defined identically as the member numpunct<>::do_grouping().

### 22.4.6.3.1 money_punct members [locale.moneypunct.members]

| charT | decimal_point() const; |
| string_type | thousands_sep() const; |
| string | grouping() const; |
| string_type | curr_symbol() const; |
| string_type | positive_sign() const; |
| string_type | negative_sign() const; |
| int | frac_digits() const; |
| pattern | pos_format() const; |
| pattern | neg_format() const; |

1 Each of these functions F returns the result of calling the corresponding virtual member function do_F().

### 22.4.6.3.2 money_punct virtual functions [locale.moneypunct.virtuals]

- charT do_decimal_point() const;
  1 Returns: The radix separator to use in case do_frac_digits() is greater than zero.256

- charT do_thousands_sep() const;
  2 Returns: The digit group separator to use in case do_grouping() specifies a digit grouping pattern.257

- string_type do_grouping() const;
  3 Returns: A pattern defined identically as, but not necessarily equal to, the result of numpunct<charT>::do_grouping().258

- string_type do_curr_symbol() const;
  4 Returns: A string to use as the currency identifier symbol.259

256) In common U.S. locales this is '.'.
257) In common U.S. locales this is ','.
258) To specify grouping by 3, the value is "\003" not "3".
259) For international specializations (second template parameter true) this is typically four characters long, usually three letters and a space.

- string_type do_positive_sign() const;
- string_type do_negative_sign() const;
  5 Returns: do_positive_sign() returns the string to use to indicate a positive monetary value;260 do_negative_sign() returns the string to use to indicate a negative value.

- int do_frac_digits() const;
  6 Returns: The number of digits after the decimal radix separator, if any.261

- pattern do_pos_format() const;
- pattern do_neg_format() const;
  7 Returns: The specializations required in Table 82 (22.3.1.1), namely moneypunct<char>, moneypunct<wchar_t>, moneypunct<char, true>, and moneypunct<wchar_t, true>, return an object of type pattern initialized to { symbol, sign, none, value }.262

## 22.4.6.4 Class template moneypunct_byname [locale.moneypunct.byname]

```cpp
namespace std {
template <class charT, bool Intl = false>
class moneypunct_byname : public moneypunct<charT, Intl> {
public:
typedef money_base::pattern pattern;
typedef basic_string<charT> string_type;
explicit moneypunct_byname(const char*, size_t refs = 0);
explicit moneypunct_byname(const string&, size_t refs = 0);
protected:
~moneypunct_byname();
};
}
```

## 22.4.7 The message retrieval category [category.messages]

1 Class messages<charT> implements retrieval of strings from message catalogs.

### 22.4.7.1 Class template messages [locale.messages]

```cpp
namespace std {
class messages_base {
public:
typedef int catalog;
};
}
template <class charT>
class messages : public locale::facet, public messages_base {
public:
typedef charT char_type;
typedef basic_string<charT> string_type;
explicit messages(size_t refs = 0);
```

260) This is usually the empty string.
261) In common U.S. locales, this is 2.
262) Note that the international symbol returned by do_curr_symbol() usually contains a space, itself; for example, "USD ".
