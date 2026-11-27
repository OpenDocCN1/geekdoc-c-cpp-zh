ct.widen(src, src + sizeof(src) - 1, atoms);
Returns: An iterator pointing immediately beyond the last character recognized as part of a valid monetary quantity.

# 22.4.6.2 Class template money_put

```
namespace std {
    template <class charT, class OutputIterator = ostreambuf_iterator<charT>>
    class money_put : public locale::facet {
    public:
        using char_type = charT;
        using iter_type = OutputIterator;
        using string_type = basic_string<charT>;

        explicit money_put(size_t refs = 0);

        iter_type put(iter_type s, bool intl, ios_base& f,
                      char_type fill, long double units) const;
        iter_type put(iter_type s, bool intl, ios_base& f,
                      char_type fill, const string_type& digits) const;

        static locale::id id;

    protected:
        ~money_put();
        virtual iter_type do_put(iter_type, bool, ios_base&, char_type fill,
                                 long double units) const;
        virtual iter_type do_put(iter_type, bool, ios_base&, char_type fill,
                                 const string_type& digits) const;
    };
}
```

# 22.4.6.2.1 money_put members

```
iter_type put(iter_type s, bool intl, ios_base& f, char_type fill,
                long double quant) const;
iter_type put(iter_type s, bool intl, ios_base& f, char_type fill,
              const string_type& quant) const;
```

# 22.4.6.2.2 money_put virtual functions

```
iter_type do_put(iter_type s, bool intl, ios_base& str,
                 char_type fill, long double units) const;
iter_type do_put(iter_type s, bool intl, ios_base& str,
                 char_type fill, const string_type& digits) const;
```

Effects: Writes characters to s according to the format specified by a money punct<charT, Intl> facet reference mp and the character mapping specified by a ctype<charT> facet reference ct obtained from the locale returned by str.getloc(), and str.flags(). The argument units is transformed into a sequence of wide characters as if by ct.widen(buf1, buf1 + sprint(buf1, "%.0Lf", units), buf2) for character buffers buf1 and buf2. If the first character in digits or buf2 is equal to ct.widen('-'), then the pattern used for formatting is the result of mp.neg_format(); otherwise the pattern is the result of mp.pos_format(). Digit characters are written, interspersed with any thousands separators and