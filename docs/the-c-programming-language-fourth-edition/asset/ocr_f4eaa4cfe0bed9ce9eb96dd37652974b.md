```
Form& lowercase();
Form& precision(int p) { prc = p; return *this; }
Form& width(int w) { wdt = w; return *this; }
// applies to all types
Form& fill(char);
Form& plus(bool b = true);
// explicit plus
Form& trailing_zeros(bool b = true);
// print trailing zeros
// ...
};
```

The idea is that a **Form** holds all the information needed to format one data item. The default is chosen to be reasonable for many uses, and the various member functions can be used to reset individual aspects of formatting. The () operator is used to bind a value with the format to be used to output it. A **Bound_form** (that is, a Form plus a value) can then be output to a given stream by a suitable << function:

```
ostream& operator<<(ostream& os, const Bound_form& bf)
{

ptg10564057
ostringstream s;
// §38.2.2
```