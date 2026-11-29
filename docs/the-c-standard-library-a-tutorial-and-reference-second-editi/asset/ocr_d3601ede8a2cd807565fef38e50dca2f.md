The _byname classes are used internally by the locale constructors that take a name as an argument. For each of the standard facets supporting a name, the corresponding _byname class is used to construct an instance of the facet.

# 16.4.1 Numeric Formatting

Numeric formatting converts between the internal representation of numbers and the corresponding textual representations. The iostream operators delegate the conversion to the facets of the locale::numeric category. This category is formed by three facets:

+   1. numpunct, which handles punctuation symbols used for numeric formatting and parsing
+   2. num_put, which handles numeric formatting
+   3. num_get, which handles numeric parsing

In short, the facet num_put does the numeric formatting described for iostreams in Section 15.7, page 779, and num_get parses the corresponding strings. Additional flexibility not directly accessible through the interface to the streams is provided by the numpunct facet.

# Numeric Punctuation

The numpunct< facet controls the symbol used as the decimal point, the insertion of optional thousands separators, and the strings used for the textual representation of Boolean values. Table 16.7 lists the members of numpunct<>.

| Expression | Meaning |
|---|---|
| np.decimal_point() | Returns the character used as the decimal point |
| np.thousands_sep() | Returns the character used as the thousands separator |
| np.grouping() | Returns a string describing the positions of the thousands separators |
| np.truename() | Returns the textual representation of true |
| np.falsename() | Returns the textual representation of false |

Table 16.7. Members of the numpunct<> Facet

The numpunct<> facet takes a character type charT as the template argument. The characters returned from decimal_point() and thousand_sep() are of this type, and the functions truename() and falsename() return a basic_string<charT>. The two instantiations numpunct<char> and numpunct<wchar_t> are required.

Because long numbers are hard to read without intervening characters, the standard facets for numeric formatting and numeric parsing support thousands separators. Often, the digits representing an integer are grouped into triples. For example, one million is written like this: 1,000,000

Unfortunately, it is not used everywhere exactly like that. For example, a period is used instead of a comma in German. Thus, a German would write one million like this: 1.000.000