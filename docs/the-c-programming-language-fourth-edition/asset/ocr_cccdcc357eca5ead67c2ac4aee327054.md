```
sci8.scientific().precision(8); // scientific for mat, precision 8
cout << d << ' ' << gen4(d) << ' ' << sci8(d) << ' ' << d << '\n'; Form sci
{10,ios_base::scientific}; // scientific for mat, precision 10
cout << d << ' ' << gen4(d) << ' ' << sci(d) << ' ' << d << '\n';
}
```

A call f(1234.56789) writes:

```
1234.57 1235 1.23456789e+003 1234.57
1234.57 1235 1.2345678900e+003 1234.57
```

Note how the use of a Form doesn't affect the state of the stream, so that
the last output of d has the same default format as the first.

ptg10564057

Here is a simplified implementation:

```
class Form;
// our for matting type
struct Bound_form {
// Form plus value
const Form& f;
double val;
};
class Form {
friend ostream& operator<<(ostream&, const Bound_form&); int prc;
```