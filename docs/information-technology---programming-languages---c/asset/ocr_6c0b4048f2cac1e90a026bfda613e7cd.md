```
base == 16 ? ios_base::hex :
ios_base::fmtflags(0), ios_base::basefield);
}
```

The expression out << setbase(base) shall have type basic_ostream<charT, traits>& and value out. The expression in >> setbase(base) shall have type basic_istream<charT, traits>& and value in.

```
unspecified setfill(char_type c);
```

Returns: An object of unspecified type such that if out is an object of type basic_ostream<charT, traits>& and c has type charT then the expression out << setfill(c) behaves as if it called f(out, c), where the function f is defined as:

```
template<class CharT, class traits>
void f(basic_ios<charT, traits>& str, charT c) {
  // set fill character
  str.fill(c);
}
```

The expression out << setfill(c) shall have type basic_ostream<charT, traits>& and value out.

```
unspecified setprecision(int n);
```

Returns: An object of unspecified type such that if out is an object of type basic_ostream<charT, traits>& then the expression out << setprecision(n) behaves as if it called f(out, n), or if in is an object of type basic_istream<charT, traits>& then the expression in >> setprecision(n) behaves as if it called f(in, n), where the function f is defined as:

```
void f(ios_base& str, int n) {
  // set precision
  str.precision(n);
}
```

The expression out << setprecision(n) shall have type basic_ostream<charT, traits>& and value out. The expression in >> setprecision(n) shall have type basic_istream<charT, traits>& and value in.

```
unspecified setw(int n);
```

Returns: An object of unspecified type such that if out is an instance of basic_ostream<charT, traits>& then the expression out << setw(n) behaves as if it called f(out, n), or if in is an object of type basic_istream<charT, traits>& then the expression in >> setw(n) behaves as if it called f(in, n), where the function f is defined as:

```
void f(ios_base& str, int n) {
  // set width
  str.width(n);
}
```

The expression out << setw(n) shall have type basic_ostream<charT, traits>& and value out. The expression in >> setw(n) shall have type basic_istream<charT, traits>& and value in.

# 27.7.5 Extended manipulators [ext.manip]

The header <iosmanip> defines several functions that support extractors and inserters that allow for the parsing and formatting of sequences and values for money and time.