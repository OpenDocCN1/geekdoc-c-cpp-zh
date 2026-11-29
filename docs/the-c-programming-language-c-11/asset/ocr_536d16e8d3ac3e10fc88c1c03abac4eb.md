```
public:
    explicit Form(int p = 6, ios_base::fmtflags f = 0, int w = 0) : prc(p), fmt(f), wdt(w) {
        Bound_form Form::operator()(double d) const     // make a Bound_form for "this and d
        {
            return Bound_form(*this,d);
        }
    }
    Form& scientific() { fmt = ios_base::scientific; return *this; }
    Form& fixed() { fmt = ios_base::fixed; return *this; }
    Form& general() { fmt = 0; return *this; }
    Form& uppercase();
    Form& lowercase();
    Form& precision(int p) { prc = p; return *this; }
    Form& width(int w) { wdt = w; return *this; }     // applies to all types
    Form& fill(char);
    Form& plus(bool b = true);          // explicit plus
    Form& trailing_zeros(bool b = true);  // print trailing zeros
    ...
};
```

The idea is that a Form holds all the information needed to format one data item. The default is chosen to be reasonable for many uses, and the various member functions can be used to reset individual aspects of formatting. The () operator is used to bind a value with the format to be used to output it. A Bound_form (that is, a Form plus a value) can then be output to a given stream by a suitable << function.

```
ostream& operator<<(ostream& os, const Bound_form& bf)
{
    ostrstream s;
    s.precision(bf.fmt.prc);        // §38.2.2
    s.setf(bf.fmt.fmt,ios_base::floatfield);
    s << bf.val;                    // compose string in s
    return os << s.str();           // output s to os
}
```

Writing a less simplistic implementation of << is left as an exercise.

Note that these declarations make the combination of << and () into a ternary operator; cout<<s<c4(d) collects the ostream, the format, and the value into a single function before doing any real computation.

# 38.5 Stream Iterators

In <iterator>, the standard library provides iterators to allow input and output streams to be viewed as sequences [input-begin:end-of-input) and [output-begin:end-of-output):