
```
curr_symbol:  €
positive_sign:
negative_sign: -
frac_digits:  2
pos_format:   sign value space symbol
neg_format:   sign value space symbol

moneypunct in locale "German_Germany.1252":
decimal_point: ,
thousands_sep: .
grouping:     3
curr_symbol:  EUR
positive_sign:
negative_sign: -
frac_digits:  2
pos_format:   symbol sign none value
neg_format:   symbol sign none value
```

As you can see, the German format changes the decimal point and the thousands separator (used to group three digits), and depending on the second template parameter intl, the currency symbol is either the euro symbol or EUR. Note also that the German format differs in a way that the euro symbol is placed after the value, whereas EUR is placed before the value with no space. See page 880 for an application of these formats.

## Monetary Punctuation in Detail

```
namespace std {
class money_base {
public:
    enum part { none, space, symbol, sign, value };
    struct pattern {
        char field[4];
    };
};
```

Type pattern is used to store four values of type part that form a pattern describing the layout of a monetary value. Table 16.12 lists the five possible parts that can be placed in a pattern.

The moneypunct<> facet defines two functions that return patterns: the function neg_format() for negative values and the function pos_format() for non-negative values. In a pattern, each of parts sign, symbol, and value is mandatory, and one of the parts none and space has to appear. This does not mean, however, that a sign or a currency symbol is printed. What is printed at the positions indicated by the parts depends on the values returned from other members of the facet and on the formatting flags passed to the functions for formatting.

| Value | Meaning |
| :--- | :--- |
| none | At this position, spaces may appear but are not required. |
| space | At this position, at least one space is required. |
| sign | At this position, a sign may appear. |
| symbol | At this position, the currency symbol may appear. |
| value | At this position, the value appears. |

### Table 16.12. Parts of Monetary Layout Patterns

Only the value always appears. It is placed at the position where the part value is located in the pattern. The value has exactly frac_digits() fractional digits, with decimal_point() used as the decimal point unless there are no fractional digits, in which case no decimal point is used.

When reading monetary values, thousands separators are allowed but not required in the input. When present, they are checked for correct placements according to grouping(). If grouping() is empty, no thousands separators are allowed. The character used for the thousands separator is the one returned from thousands_sep(). The rules for the placement of the thousands separators are identical to the rules for numeric formatting (see Section 16.4.1, page 870). When monetary values are printed, thousands separators are always inserted according to the string returned from grouping(). When monetary values are read, thousands separators are optional unless the grouping string is empty. The correct placement of thousands separators is checked after all other parsing is successful.

Note that decimal_point() and thousands_sep() might return '\0' to signal no (special) defined character.

The parts space and none control the placement of spaces. The part space is used at a position where at least one space is required. During formatting, if ios_base::internal is specified in the format flags, fill characters are inserted at the position of the space or the none part. Of course, filling is done only if the minimum width specified is not used with other characters. The character used as the space character is passed as the argument to the functions for the formatting of monetary values. If the formatted value does not contain a space, none can be placed at the last position. The parts space and none may not appear as the first part in a pattern, and space may not be the last part in a pattern.

Signs for monetary values may consist of more than one character. For example, in certain contexts, parentheses around a value are used to indicate negative values. At the position where the sign appears in the pattern, the first character of the sign appears. All other characters of the sign appear at the end after all other components. If the string for a sign is empty, no character indicating the sign appears. The character that is to be used as a sign is determined with the function positive_sign() for non-negative values and negative_sign() for negative values.

At the position of the symbol part, the currency symbol appears. The symbol is present only if the formatting flags used during formatting or parsing have the ios_base::showbase flag set. The string returned from the function curr_symbol() is used as the currency symbol, which is a local symbol to be used to indicate the currency if the second template argument is false (the default). Otherwise, an international currency symbol is used. In this example for the German locale, the international symbol EUR is used. With the second template argument to money_put<> being false, the euro symbol would be used instead.

Table 16.13 illustrates all this, using the value $-1234.56 as an example. Of course, this means that the showbase flag is set, frac_digits() returns 2, and a width of 0 is always used.

| Pattern | Sign | Result |
|---|---|---|
| symbol none sign value | $ | $1234.56 |
| symbol none sign value | - | $-1234.56 |
| symbol space sign value | - | $ -1234.56 |
| symbol space sign value | () | ($ 1234.56) |
| sign symbol space value | () | ($ 1234.56) |
| sign value space symbol | () | (1234.56 $) |
| symbol space value sign | - | $ 1234.56- |
| sign value space symbol | - | -1234.56 $ |
| sign value none symbol | - | -1234.56$ |

### Table 16.13. Examples of Using the Monetary Pattern

The standard requires that the instantiations money_put<char>, money_put<wchar_t>, money_put<char, true>, and money_put<wchar_t, true> be stored in each locale.

## Monetary Formatting

The money_put<> facet is used to format monetary values. It is a template that takes a character type charT as the first template argument and an output iterator OutIt as the second. The output iterator defaults to ostreambuf_iterator<charT>. The overloaded member function put() produces a sequence of characters corresponding to the specified format (see Table 16.14).

| Expression | Meaning |
|---|---|
| tp.put(to, it, fs, fill, valAsDouble) | Converts the monetary value passed as long double |
| tp.put(to, it, fs, fill, valAsString) | Converts the monetary value passed as string |

### Table 16.14. Members of the money_put<> Facet

As you can see, both put() members of the money_put<> facet use the following arguments:

- to is the output iterator to which the monetary value is written. put() returns a copy of this iterator with the position immediately after the last character written. Here, you can also pass a stream, which will be converted into a stream iterator.
- intl is a Boolean value specifying whether the international currency symbol shall be used. Thus, it specifies the second template parameter of the money_put facet that is used.
- f is a stream object of type std::ios_base that defines the formatting. It is usually a stream, imbued by the required locale, facets, and formatting state, such as the field width and showbase to force the currency symbol.
- fill is a character to use in case a filling character is needed.
- The last argument specifies the value that is formatted. You can either pass it as long double or as std::string. If the argument is a string, this string may consist only of decimal digits with an optional leading minus sign. If the first character of the string is a minus sign, the value is formatted as a negative value. After it is determined that the value is negative, the minus sign is discarded. The number of fractional digits in the string is determined from the member function frac_digits() of the moneypunct facet.

The following program demonstrates how to use the money_put<> facet:

```
// i18n/moneyput.cpp

#include <locale>
#include <iostream>
#include <exception>
#include <cstdlib>

using namespace std;

int main()
{
    try
    {
    // use German locale:
    #ifdef _MSC_VER
        locale loc("deu_deu.1252");
    #else
        locale loc("de_DE");
    #endif
        const money_put<char>& mp = use_facet<money_put<char> >(loc);

        // ensure that the money_put<> facet impacts the output and currency is written:
        cout.imbue(loc);
        cout << showbase;

        // use double as monetary value (use local symbol)
        mp.put(cout, false, cout, ' ', 12345.678);
        cout << endl;

        // use string as monetary value (use international symbol)
        mp.put(cout, true, cout, ' ', "12345.678");
        cout << endl;
    }
    catch (const std::exception& e)
    {
        cerr << "EXCEPTION: " << e.what() << endl;
        return EXIT_FAILURE;
    }
}
```
