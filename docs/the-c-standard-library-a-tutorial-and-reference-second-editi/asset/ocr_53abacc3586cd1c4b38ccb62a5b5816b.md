| Expression | Effect |
| :--- | :--- |
| `strm << c` | Writes the complex number c to the output stream strm |
| `strm >> c` | Reads the complex number c from the input stream strm |

# Table 17.9. I/O Operations of Class complex<>

In particular, the output operator is defined as equivalent to the following implementation:

```
template <typename T, typename charT, typename traits>
std::basic_ostream<charT,traits>&
operator << (std::basic_ostream<charT,traits>& strm,
             const std::complex<T>& c)
{
    // temporary value string to do the output with one argument
    std::basic_ostringstream<charT,traits> s;

    s.flags(strm.flags());
    // copy stream flags
    s.imbue(strm.getloc());
    // copy stream locale
    s.precision(strm.precision());
    // copy stream precision

    // prepare the value string
    s << '(' << c.real() << ',' << c.imag() << ')';;

    // write the value string
    strm << s.str();

    return strm;
}
```

The input operator provides the ability to read a complex number with one of the following formats:

+   - (realpart, imagpart)
+   - (realpart)
+   - realpart

If none of the formats fits according to the next characters in the input stream, the `ios::failbit` is set, which might throw a corresponding exception (see Section 15.4.4, page 762).

Unfortunately, you can't specify the separator of complex numbers between the real and the imaginary parts. So, if you have a comma as a "decimal point", as in German, I/O looks really strange. For example, if you have a complex number with 4.6 as the real part and 2.7 as the imaginary part would be written as

(4,6,2,7)

See Section 17.2.2, page 927, for an example of how to use the I/O operations.