| Expression | Meaning |
| :--- | :--- |
| mp.decimal_point() | Returns a character to be used as the decimal point |
| mp.thousands_sep() | Returns a character to be used as the thousands separator |
| mp.grouping() | Returns a string specifying the placement of the thousands separators |
| mp.curr_symbol() | Returns a string with the currency symbol |
| mp.positive_sign() | Returns a string with the positive sign |
| mp.negative_sign() | Returns a string with the negative sign |
| mp.frac_digits() | Returns the number of fractional digits |
| mp.pos_format() | Returns the format to be used for non-negative values |
| mp.neg_format() | Returns the format to be used for negative values |

Table 16.11. Members of the moneypunct<> Facet

```
using namespace std;

// output operator for pos_format() and neg_format():
ostream& operator<< (ostream& strm, moneypunct<char>::pattern p)
{
    for (int i=0; i<4; ++i) {
        auto f = p.field[i];
        strm << (f==money_base::none ? "none" :
                 f==money_base::space ? "space" :
                 f==money_base::symbol ? "symbol" :
                 f==money_base::sign ? "sign" :
                 f==money_base::value ? "value" :
                 "???") << " ";
    }
    return strm;
}
```

```
template <bool intl>
void printMoneypunct (const string& localeName)
{
    locale loc(localeName);
    const moneypunct<char,intl>& mp
        = use_facet<moneypunct<char,intl>>(loc);
    cout << "moneypunct in locale \"" << loc.name() << "\":\n" << endl;
    cout << " decimal_point: " << (mp.decimal_point()=='\0' ?
                               mp.decimal_point() : '.') << endl;
    cout << " thousands_sep: " << (mp.thousands_sep())=='\0' ?
                               mp.thousands_sep() : ' ') << endl;
    cout << " grouping: ";
```