
## Chapter 39 Locales

Basically, num_get is organized like num_put (§39.4.2.2). Since it reads rather than writes, get() needs a pair of input iterators, and the argument designating the target of the read is a reference.

```cpp
In get(In b, In e, ios_base& s, ios_base::iostate& r, long& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, long long& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, unsigned short& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, unsigned int& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, unsigned long& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, unsigned long long& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, float& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, double& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, long double& v) const;
In get(In b, In e, ios_base& s, ios_base::iostate& r, void*& v) const;
```

The iostate variable r is set to reflect the state of the stream. If a value of the desired type could not be read, failbit is set in r; if the end-of-input was reached, eofbit is set in r. An input operator will use r to determine how to set the state of its stream. If no error was encountered, the value read is assigned through v; otherwise, v is left unchanged.

A sentry is used to ensure that the stream's prefix and suffix operations are performed (§38.4.1).

In particular, the sentry is used to ensure that we try to read only if the stream is in a good state to start with. For example, an implementer of istream might write:

```cpp
template<class C, class Tr>
basic_istream<C, Tr>& basic_istream<C, Tr>::operator>>(double& d)
{
    sentry guard(*this); // see §38.4.1
    if (!guard) return *this;

    iostate state = 0; // good
    istreambuf_iterator<C, Tr> eos;
    try {
        double dd;
        use_facet<num_get<C, Tr>>(getloc()).get(*this, eos, *this, state, dd);
        if (state == 0 || state == eofbit) d = dd;
        // set value only if get() succeeded
        setstate(state);
    }
    catch (...) {
        handle_ioexception(*this); // see §39.4.2.2
    }
    return *this;
}
```

I took care not to modify the target of the >> unless the read operation succeeded. Unfortunately, that cannot be guaranteed for all input operations.

Exceptions enabled for the istream will be thrown by setstate() in case of error (§38.3).

By defining a numpunct, such as My_punct from §39.4.2.1, we can read using nonstandard punctuation. For example:

```cpp
void f()
{
    cout << "style A: ";
    int i1;
    double d1;
    cin >> i1 >> d1;
    // read using standard "12345678" format
    locale loc(locale::classic(), new My_punct);
    cin.imbue(loc);
    cout << "style B: ";
    int i2;
    double d2;
    cin >> i2 >> d2;
    // read using the " 12_345_678" format
}
```

If we want to read really unusual numeric formats, we have to override do_get(). For example, we might define a num_get that reads Roman numerals, such as XXI and MM.

### 39.4.3 Money Formatting

The formatting of monetary amounts is technically similar to the formatting of “plain” numbers (§39.4.2). However, the presentation of monetary amounts is even more sensitive to cultural differences. For example, a negative amount (a loss, a debit), such as –1.25, should in some contexts be presented as a (positive) number in parentheses: (1.25). Similarly, color is in some contexts used to ease the recognition of negative amounts.

There is no standard “money type.” Instead, the money facets are meant to be used explicitly for numeric values that the programmer knows to represent monetary amounts. For example:

```cpp
struct Money {
    // simple type to hold a monetary amount
    using Value = long long;
    // for currencies that have suffered inflation
    Value amount;
};
// ...
void f(long int i)
{
    cout << "value= " << i << " amount= " << Money{i} << '\n';
}
```

The task of the monetary facets is to make it reasonably easy to write an output operator for Money so that the amount is printed according to local convention (see §39.4.3.2). The output would vary depending on cout’s locale. Possible outputs are:

```text
value= 1234567 amount= $12345.67
value= 1234567 amount= 12345,67 DKK
value= 1234567 amount= CAD 12345,67
value= -1234567 amount= $-12345.67
value= -1234567 amount= -€12345.67
value= -1234567 amount= (CHF12345,67)
```

For money, accuracy to the smallest currency unit is usually considered essential. Consequently, I adopted the common convention of having the integer value represent the number of cents (pence, øre, fils, cents, etc.) rather than the number of dollars (pounds, kroner, dinar, euro, etc.). This convention is supported by moneypunct’s frac_digits() function (§39.4.3.1). Similarly, the appearance of the “decimal point” is defined by decimal_point().

The facets money_get and money_put provide functions that perform I/O based on the format defined by the money_base facet.

A simple Money type can be used to control I/O formats or to hold monetary values. In the former case, we cast values of (other) types used to hold monetary amounts to Money before writing, and we read into Money variables before converting them to other types. It is less error-prone to consistently hold monetary amounts in a Money type; that way, we cannot forget to cast a value to Money before writing it, and we don’t get input errors by trying to read monetary values in locale-insensitive ways. However, it may be infeasible to introduce a Money type into a system that wasn’t designed for that. In such cases, applying Money conversions (casts) to read and write operations is necessary.

### 39.4.3.1 Money Punctuation

The facet controlling the presentation of monetary amounts, money_punct, naturally resembles the facet for controlling plain numbers, numpunct (§39.4.2.1):

```cpp
class money_base {
public:
    enum part {
        // parts of value layout
        none, space, symbol, sign, value
    };
    struct pattern {
        // layout specification
        char field[4];
    };
};
template<class C, bool International = false>
class money_punct : public locale::facet, public money_base {
public:
    using char_type = C;
    using string_type = basic_string<C>;
    // ...
};
```

The money_punct member functions define the layout of money input and output: money_punct<C, International> facet (§iso.22.4.6.3)

```cpp
C decimal_point() const; // E.g., '.'
C thousands_sep() const; // E.g., ','
string grouping() const; // E.g., "" meaning "no grouping"
string_type curr_symbol() const; // E.g., "$"
string_type positive_sign() const; // E.g., ""
string_type negative_sign() const; // E.g., "--"
int frac_digits() const; // Number of digits after ".", e.g., 2
pattern pos_format() const; // symbol, space, sign, none, or value
pattern neg_format() const; // symbol, space, sign, none, or value
static const bool intl = International; // Use three-letter international abbreviations
```

The facilities offered by money_punct are intended primarily for use by implementers of money_put and money_get facets (§39.4.3.2, §39.4.3.3).

A _byname version (§39.4, §39.4.1) of money_punct is provided:

```cpp
template<class C, bool Intl = false>
class money_punct_byname : public money_punct<C, Intl> {
    // ...
};
```

The decimal_point(), thousands_sep(), and grouping() members behave as in numpunct.

The curr_symbol(), positive_sign(), and negative_sign() members return the string to be used to represent the currency symbol (for example, $, ¥, INR, DKK), the plus sign, and the minus sign, respectively. If the International template argument is true, the intl member will also be true, and "international" representations of the currency symbols will be used. Such an "international" representation is a four-character C-style string. For example:
